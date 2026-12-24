# DefaultBerth 1.0

[配布ZIPをダウンロード](./DefaultBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


日本語（配布ZIP内: `README.ja.md`） · MIT · Offline XSD default/fixed attribute migration review

A warehouse XML file omits an attribute because its XML Schema supplies a default. The next revision of that schema supplies a different value. The exact same XML bytes validate successfully under both versions, yet a schema-augmenting consumer receives different attributes. A plain XML parser may receive no value at all.

DefaultBerth compares the same XML document under two explicit, self-contained XSDs, inventories raw versus native-materialized attributes, and can preserve selected old materialized lexical values by inserting explicit attributes in a separate XML copy. It validates every candidate under the new schema and revalidates the complete selected batch, without changing either schema or unselected original bytes. It does not infer the correct default, replace existing explicit attributes, retrieve dependencies, or publish anything.

## Try a synthetic migration

Python 3.10+ and free lxml (tested with 6.1.1 / 5.4.0). Use a trusted installed copy or obtain it via the official package index if needed. The tool operates offline.

~~~sh
python default_berth.py audit examples/generated/before.xsd examples/generated/after.xsd examples/generated/source.xml
python default_berth.py prepare examples/generated/before.xsd examples/generated/after.xsd examples/generated/source.xml examples/generated/plan.json my-prepared.xml
~~~

The first example intentionally exits 3: exact original XML passes both schemas, but 15 materialized attributes differ. Seven old lexical values individually qualify as pin candidates; two newly supplied defaults have no old attribute value to retain; four old values would violate the new fixed constraint or undeclared-attribute rule; two qualified attributes are not supported for literal insertion. The plan deliberately selects only five eligible pins. Open prepared.xml in the package to see the sample byte-preserving result; namespace prefixes, CRLF, comments, other attributes, existing explicit manual values and unselected start tags remain.

The prepared copy validates under the **new** schema. It may no longer validate under the old schema or have the old consumer's semantics in full. The operation is an intentional local XML change, not a guarantee of old-schema compatibility, semantic equivalence or approval of the newly published schema.

## Your own local XML

1. Supply the old and revised XSD files and the exact same original XML instance. Both schemas must validate that original. A failed validation is a refusal, not a partial “no changes” result. Run audit and read the attr-by-attr receipt.
2. A node ID is the path of **one-based element-child positions**, starting at /1 (the root); comments are excluded from position counts. Example /1/3/2 is the second element child of the third element child of root. The receipt includes expanded element/attribute names, source line, raw attribute in the parsed XML, before/after values and origin. IDs bind only to the exact original XML bytes, not inferred document identity.
3. For attributes marked candidate, inspect the business intent and new schema. Copy plan_template and fill in only the reviewed desired pins, using the exact old value. Bind to the exact three source file hashes:

~~~json
{
  "source_sha256": "COPY_XML_DIGEST",
  "before_schema_sha256": "COPY_OLD_XSD_DIGEST",
  "after_schema_sha256": "COPY_NEW_XSD_DIGEST",
  "pins": [
    {"node":"/1/1","attribute":"mode","old_value":"old"}
  ]
}
~~~

4. Run prepare with the same XSDs, XML, plan and a new output filename. All selections must pass. An empty selection makes an exact copy. The app inserts attributes only at verified start-tag byte positions; it does not reserialize the XML. New output uses exclusive creation. Never overwrite your original.
5. Verify the copy in the intended downstream schema validator/consumer, including the schema's other type and identity constraints. It may have new explicit values where the old input was silent. If the output process fails or an I/O error occurs, do not use a partial destination.

Exit 0 for audit means no detected attribute-materialization changes; 3 means complete receipt with at least one change. Prepare 0 means selected pins verified; unselected attribute changes can remain. Exit 2 is invalid/unsupported input, stale plan, unsafe selection, native failure or I/O refusal. JSON is printed to stdout, diagnostics to stderr; redirect to a new report filename, never onto an input.

## Receipt and candidate meanings

We separately perform actual native XSD validation with no inserted defaults and with lxml XMLSchema(attribute_defaults=True). Every original explicit parsed attribute and the element/text shape must be identical after attribute augmentation; otherwise we refuse. For each existing element, a union of raw/old/new attribute names yields an exact parsed lexical string (or absence, represented by null).

- explicit: already in the original parsed XML, not overwritten by the app.
- materialized: absent in the original and supplied by that validator (e.g. default/fixed). This is an observable insertion, not a full declaration provenance/typed PSVI record.
- absent: neither explicitly present nor supplied by that validation.
- candidate: an old materialized attribute lexical value differs or is absent after migration, the attribute is an unqualified simple ASCII XML name, and a native single-pin trial validates under the new XSD.
- hold_new_schema: individually proposed old literal violates the new XSD. Native diagnostic is included (wording depends on validator version).
- hold_old_absent: no old materialized value to insert; preserving absence is not accomplished by inserting a synthetic value.
- hold_qualified_or_unsupported: qualified/nonadmitted name; no guessed prefixes or namespace rewrites.

An individual candidate is **not** a batch approval. The synthetic guard includes a revised xs:unique constraint: each of two old defaults can be inserted individually, but both together produce a duplicate and are refused as one transaction. After the selected batch, the native new schema must validate and every unselected materialized attribute, explicit attribute and element/text shape must match the original-new-schema observation. Expat independently supplies and cross-checks source XML start-tag positions and attribute maps. The copy's original bytes outside inserted attributes are verified by removing only the inserted slices.

**Lexical scope:** the recorded values are exactly what the parsed/native-augmented XML tree stores (after ordinary XML parsing and any default-value normalization by the validator). They are not generalized XSD value-space equivalence, PSVI metadata, QName binding semantics, units or business meaning. The same stored lexical value can change type semantics under a new schema even if audit says clear. Atomized values, absent elements, element defaults, namespace and other semantic changes are not audited or restored. Use this only when the old literal is actually the intended value.

## Primary sources and concrete difference

- [W3C XML Schema 1.0 Structures, attribute declarations and value constraints](https://www.w3.org/TR/xmlschema-1/#cAttribute_Declarations) defines how default/fixed attribute values can be supplied to the post-schema-validation infoset when missing; fixed constrains existing values as well. [XML Schema Primer](https://www.w3.org/TR/xmlschema-0/) explains the distinction between absent attributes and empty elements.
- [lxml XMLSchema API](https://lxml.de/3.4/api/lxml.etree.XMLSchema-class.html) documents attribute_defaults insertion of default/fixed attributes on validated trees. [libxml2 XML Schema API](https://gnome.pages.gitlab.gnome.org/libxml2/html/xmlschemas_8h.html) provides the real native validation interface exercised separately in the tests.
- Existing ScopeKeyLedger checks scoped XSD key/keyref identity under a fixed schema; QNameReceipt concerns QName binding; BaseTether concerns XML base resolution; FallbackQuay concerns XInclude. The local README inventory and Masanori-Spec XSD default search found no direct duplicate of this same-instance, two-schema attribute-materialization drift and selective old-literal pin gate. Native validators already materialize defaults; this app is the migration comparison/explicit-edit workflow, not a new XSD processor, a patent claim or proof of demand.

## Limits

- Trusted ordinary XML 1.0 UTF-8 without BOM, conventional optional XML declaration, ≤2 MiB instance and ≤512 KiB per schema, ≤3,000 elements in each, depth ≤64 for instance, ≤64 explicit/materialized attributes per element and each value ≤4,096 chars. ≤200 changed attributes, ≤100 selected pins, 64 KiB plan. No DTD/custom entities, processing instructions, XInclude, XML signature elements, xml:base or xsi:* attributes. XML comments are preserved; main source bytes are never reserialized. No external parser resolution.
- Self-contained native XSD 1.0 only. No include/import/redefine/override/schemaLocation, no element default/fixed value constraints, external schema resolution denied. Native schema compiler/validator must accept. Attribute defaults/fixed may be declared via more complex XSD structures, but only their actually materialized lexical outcomes are reported. No generalized XSD schema-diff or type-system equivalence claim. No qualified-attribute insertions, no namespace declarations added, only ASCII simple unqualified XML attribute names ≤80 chars. No automatic rewriting of explicit values or deletion of new default values.
- Trusted local inputs only; not a sandbox, validator of arbitrary security, signed-document workflow, authentication, data protection, business compliance, lexical-to-typed conversion tool or real publication application. Result reports contain parsed attribute values; handle locally. Other OS, other validator families, real-world consumer configuration, actual customers and demand unverified.

## Verification

~~~sh
python tests/oracle.py
python tests/guards.py
python tests/fixtures.py rebuilt-examples
~~~

Each Python 3.12.16/lxml 6.1.1/libxml2 2.14.6 and Python 3.13.5/lxml 5.4.0/libxml2 2.9.14: 100 independently generated XML+XSD pairs, 3,244 attribute rows, 1,450 lexical attribute changes, 692 individually valid candidates, 540 new-schema holds, 158 old-absent holds, 60 qualified holds; 338 exact selected pins, 1,112 unselected changes preserved, 100 prepared copies, 26 byte-identical no-op copies. An installed system libxml2 2.9.14 C API consumer independently performed 300 attribute-materializing and 200 nonaugmented validations per runtime on synthetic inputs, agreeing with the generation-time attribute model. This is a separate native interface, not a different validator family. 43 refusal/control cases, including individual-versus-batch uniqueness and escaped attribute controls. Final complete generated suites use the public main entry function in process; actual sample CLI subprocesses also run. See verification/ for exact reports.
