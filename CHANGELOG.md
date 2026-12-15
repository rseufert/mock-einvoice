# Changelog

Every release of [mock-einvoice](https://pypi.org/project/mock-einvoice/). The
format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the
versions follow [semantic versioning](https://semver.org/spec/v2.0.0.html) -
while the major version is 0, a minor bump may change behaviour, and each entry
says so where it does.

## [Unreleased]

### Fixed

- **An element sent twice where the standard has one is always reported**
  ([#54]). `REPEATED` makes a document invalid, and was dropped when any
  published rule, even one that only warns, had something to say inside the
  second element: an unwanted element there turned an invalid invoice into a
  valid one. It is dropped now only where a rule that fails the document
  reports that very element.
- **A valid invoice whose automatic acknowledgement cannot be written gets its
  answer** ([#53]). One sent under Billing with Response with the type code
  `817`, `875`, `876` or `877` was held, and the connection closed with nothing said, so a sender
  that tried again was held twice. It is `201`, and `"unanswered"` on it
  (`Held.unanswered` in Python) says why no acknowledgement was given.
- **A delivery to an address that does not answer in HTTP is a failed
  delivery** ([#56]). The caller of `POST /_mock/sent` got no answer, and the
  document was recorded with the failure nowhere. It is `201`, with the error
  in `delivery`. `--buyer-url` and `--seller-url` are checked when the mock
  starts: an address such as `http://127.0.0.1:81oo` is refused there.
- **Every request is answered** ([#57]). A control character or half of a
  character in a response's note, reasons or actions, or in an order's own
  text, an order line whose amount has more than 18 digits before the point,
  and a document nested more than 100 elements deep are each a `400` now; the
  connection was closed with no answer. Anything else the mock fails on is a
  `500` with `"error": "INTERNAL"` and the exception's name, with the
  traceback still in the log. A Greek invoice number whose third part has
  thousands of digits is read, where `validate()` raised `ValueError`.
- **A supplier setting or a clock that would break later requests is refused**
  ([#58]). Text in `PATCH /_mock/supplier` with a control character or half of
  a character, and `payment_days` over 3650, are `400`; each was taken, and
  then `GET /_mock/supplier` or every new order got no answer, even after a
  reset. The clock goes no later than 9900-01-01: `--clock` refuses a later
  time, and so does `POST /_mock/advance`. Pinned at 9999-12-31 and moved a
  day, every request after it failed.

## [0.4.0] - 2026-10-22

The binding is served, and the clock can be moved. **Every stamp changes**:
it ends in `Z` now.

### Added

- **The UBL binding over HTTP** ([#39]). `GET /_mock/binding/Invoice` and
  `/_mock/binding/CreditNote` give where each business term and group is in
  the document, as a tree of elements: each node its element and its term,
  group or fixed value, the elements UBL requires that have no term among
  them. It is made from `mockeinvoice.ubl.BINDINGS`, the reader's and
  writer's own table, when asked. Where one element has several entries
  (an allowance or a charge), each says the test that picks it, as words and
  as data. A test reads this project's samples and fifty published documents
  by the served binding alone and comes to what the reader comes to. In
  Python, `ubl.described`.
- **A clock that can be moved** ([#41]). `POST /_mock/advance` takes
  `seconds` or a time `to` move to, in the query string or as JSON, and what
  is received or said afterwards is stamped then: the stamps, the date and
  time in an Invoice Response, and the dates of an invoice the supplier
  writes. It does not go backwards. In Python, `mockeinvoice.clock.Clock`,
  which a `Buyer` and a `Supplier` take as their `now`.
- `GET /_mock/health` says what time it is by the clock, as `"now"`.
- `--clock` takes a time with `Z` or an offset (`2026-10-07T11:00+02:00`),
  and a date alone.
- A time whose `+` offset a query string turned into a space
  (`?to=2026-10-07T11:00+02:00`) is refused with a word saying a `+` is
  written `%2B` there ([#44]). Only such a time: one wrong another way is
  not sent looking for a `+`.

### Changed

- The README and the package's page on PyPI point at the project's page on
  rickseufert.com ([#43](https://github.com/rseufert/mock-einvoice/pull/43)).
- **A stamp says its zone.** `"received"` and `"sent"` were
  `2026-10-07T09:00:00` and are `2026-10-07T09:00:00Z`. They were UTC before
  and are UTC now; a client that parsed them as a time with no zone has to
  take the `Z`.
- **What `--clock` means is written down, and is what it did**: the clock is
  pinned to that moment, in UTC, and stands still until it is advanced. A
  `now` given to a `Buyer` or a `Supplier` with a zone other than UTC is said
  in UTC, where its own wall time was written before.
- `--clock` refuses what is not a time with a sentence, and no longer takes
  the other forms `datetime.fromisoformat` does (a space for the `T`,
  fractions of a second).
- The tests that pick an entry of the binding (`ubl.sepa`,
  `ubl.in_accounting_currency`, and what `ubl.indicator` and
  `ubl.document_type` return) are `ubl.When` objects, called as the
  functions were. Nothing is read or written differently.

## [0.3.0] - 2026-10-10

The supplier writes an invoice itself, and the business terms can be read
from the running mock. Nothing changes for a document sent with
`POST /_mock/sent`, but for one key more in what is said of it.

### Added

- **A supplier that is told of an order, and writes and sends the invoice for
  it** ([#33]). `POST /_mock/orders` takes an order as JSON, and
  `POST /_mock/orders/<id>/invoices` writes a Peppol BIS Billing 3.0 invoice
  for it, holds it to its rules, and sends it to `--buyer-url` like any other;
  for all of the order, or for so much of some of its lines. The invoice
  names the order (BT-13) and each line's order line (BT-132). In Python,
  `Supplier.take` and `Supplier.bill`, and `mockeinvoice.order`.
  - An order is this mock's own JSON and not Peppol's UBL `Order`, whose
    rules are not built.
  - Who is selling, where to pay, the rate of VAT, the days until payment and
    the invoice numbers are the supplier's own: `GET` and
    `PATCH /_mock/supplier`. Until it is changed it is the seller of this
    project's sample invoice, and what it writes is `valid`.
  - An order whose invoice would not be `valid` is not taken
    (`422 UNBILLABLE`, with the findings).
  - Every line is VAT category `S` at the supplier's one rate. No allowances,
    charges, credit notes or XRechnung. The README lists what is made up, and
    from what.
- **The business terms over HTTP** ([#34]). `GET /_mock/terms` gives every
  business term and group the package knows (164 and 32), each with its
  number, name and kind, and `GET /_mock/terms/BT-13` or `/BG-25` gives one.
  It is made from `mockeinvoice.model.TERMS` and `GROUPS` when asked, so a
  client that cannot import the package reads the same table. In Python,
  `model.catalogue`, `term_described` and `group_described`. A finding still
  names a term by number alone.

### Changed

- **A document that was sent says which order it was written for**:
  `"order"` in `POST /_mock/sent`, `GET /_mock/sent` and `/_mock/sent/<id>`,
  `null` for one that was given finished. `GET /` lists eight paths more.
- A JSON number with a fraction in a request is read as the decimal it was
  written as, and not as a float. No request took such a number before.

## [0.2.0] - 2026-10-07

Every rule Peppol BIS Billing publishes is now built: the 71 for a seller in
Denmark, Greece, Iceland, Italy, the Netherlands, Norway or Sweden were the
last. **It changes what such a document gets:** it was "not judged" and the
server turned it away, and it is now `valid` or `invalid`.

### Added

- **Peppol's rules for a seller in Denmark, Greece, Iceland, Italy, the
  Netherlands, Norway and Sweden** ([#18]): 71 rules, 61 fatal, in
  `mockeinvoice/rules/peppol_national.py`. Every rule Peppol BIS Billing
  3.0.21 publishes is now built, 165 in all. All 282 cases Peppol publishes
  for these rules agree. Iceland's ten have no published cases and rest on
  this project's tests. **Changes behaviour:** a Peppol document from one of
  those seven countries was `not judged`, and the server turned it away with
  `NOT-JUDGED`. It is now `valid` or `invalid`. Peppol's own Swedish example
  is `valid`.
- `tools/fetch_peppol.py` fetches the unit tests for those countries and
  Peppol's three national examples as well: 167 files, from 101.

### Changed

- **No document is `not judged` any more.** The verdict, the server's
  `NOT-JUDGED` and `Report.not_built` are kept for a rule a specification
  publishes before this package has it. `Report.not_applicable` is empty for
  a Peppol document, where it listed the 71.

### Removed

- `mockeinvoice.rules.peppol.SCOPES`, `sellers_countries` and `from_`, which
  said which unbuilt national rules a document could wait on. Nothing is
  left for them to say.

## [0.1.0] - 2026-10-07

The first release. It reads and writes UBL invoices and credit notes and
holds them to every rule of the EN 16931 core, to Peppol's own rules and its
rules for Germany, and to XRechnung's; it reads, writes and holds the Peppol
Invoice Response; and over HTTP it is a buyer that takes invoices in and
answers them, and a supplier that sends them and takes the answers.

Not in it: Peppol's rules for sellers in seven other countries ([#18]), whose
documents are "not judged" and are not taken in by the server; CII, XRechnung
Extension and ZUGFeRD, which are refused by name; any real transport; and
any tie to mock-sap, which is for mock-acme to make.

What is under "Fixed" was found and fixed while this release was being
built, and was in no release.

### Added

- **The server, as a supplier** ([#27]): `POST /_mock/sent` sends a UBL
  invoice or credit note to `--buyer-url`, after holding it to its rules; one
  that is not `valid` is not sent unless `?force=true`. `POST /responses`
  takes a Peppol Invoice Response, holds it to its 82 rules, and finds the
  document it is about by number and type code; the document's status is the
  last thing its buyer said. A response that comes out of the order Peppol's
  guide gives is taken and ignored, as the guide says a seller may, and is
  marked with the rule. One process is buyer and supplier both, and two can
  be pointed at each other. The supplier writes no invoices of its own.
  `GET /` now says `"sides"`, and each entry of `/_mock/turned-away` says
  which side turned it away.
- **`GET /_mock/health` and `-q`**, as mock-sap, mock-edi and mock-bank have
  them: what starts the mocks together asks each for its health and passes
  each `-q`. The line the server prints when it starts goes to standard
  output, as theirs do.
- **The server, as a buyer** ([#25]): `mock-einvoice --port 8100`, or
  `python -m mockeinvoice`. `POST /invoices` takes a UBL invoice or credit
  note in if it is `valid`, and turns it away with its findings if it is
  `invalid`, or with the rules that were not run if it is `not judged`. The
  buyer answers Peppol documents with Invoice Responses, each held to its 82
  rules before it goes and `POST`ed to `--seller-url`: an acknowledgement on
  receipt where billing's profile makes a response a required step, and
  whatever a test asks for after that (`POST /_mock/invoices/<id>/responses`).
  It keeps to the process rules of Peppol's guide, which no Schematron file
  has (`OP-BR111-R004`, `-R005`, `-R012`, `-R014`), and `"force"` sends a
  response out of order for a seller's system to cope with. `/_mock` has what
  is held, what was turned away, a validator that keeps nothing, and a reset.
  Nothing happens with time, a duplicate is taken like the first, and nothing
  is kept on disk.
- **The Peppol Invoice Response** ([#23]): what a buyer answers an invoice
  with. A model, a reader and a writer for the UBL `ApplicationResponse`
  (`read_response`, `write_response`, `validate_response`), and all 82 of its
  published rules, pinned to release 3.0.17. Peppol's fourteen examples are
  read, written back element for element and are `valid`, and its unit tests
  agree. One rule holds a type code to UNTDID 1001; its 727 code values are
  taken from the United Nations' own directory, edition D.17A, without their
  names or descriptions.
- **XRechnung 3.0's rules** ([#19]): the 34 of a standard XRechnung document,
  `BR-DE-*`, `BR-TMP-2` and `BR-TMP-6`. Thirty-one are the same tests as
  Peppol's rules for Germany and are written once, registered under each
  layer's names. An XRechnung document with nothing found wrong is now
  `valid`: all 39 valid documents of the XRechnung test suite are. The rules
  of XRechnung Extension and CVD are not built; their documents are still
  refused by name, and a standard document does not wait on them.
- **A finding can be information** ([#19]): XRechnung publishes one rule
  flagged `information`, and it is reported as that. It is no failure and no
  warning.
- **Peppol's rules for Germany** ([#17]): `DE-R-001` to `DE-R-031` and
  `DE-R-T02`, 31 rules, asked where seller and buyer are both in Germany.
  All 65 of Peppol's unit test cases for them agree, which makes all 396 of
  its cases. A Peppol document between German parties with nothing found
  wrong is now `valid`, this project's own samples among them.
- **Peppol BIS Billing 3.0's own rules** ([#16]): the 63 Peppol asks of every
  document, `PEPPOL-EN16931-*` and `PEPPOL-COMMON-*`, among them the
  checksums of identifiers by their scheme. All 331 of Peppol's unit test
  cases for them agree. Nothing is copied from Peppol's rule file: the rules
  are written from reading its tests, and its code lists are the core's with
  the differences named.
- **A verdict of `valid`** ([#16]). A report now lists apart the unbuilt
  rules that could not apply to a document (`not_applicable`): the rules for
  a seller's country, of a document from another. They are not waited on, so
  a Peppol document from a country with no national rules, with nothing found
  wrong, is `valid`. Nine of Peppol's ten examples are.
- **The rules of the EN 16931 core about the UBL document itself** ([#11]):
  `UBL-CR`, `UBL-DT` and `UBL-SR`, 756 rules, which makes all 979 of the core
  built. They are asked of the document's elements and not of the model:
  `validate` asks them of the document as sent, and `check`, given only a
  model, of the document it would be written as. All but 26 are one of two
  tests with a different path in each; the paths are generated from the
  published rules by `tools/ubl_syntax.py` into `rules/ublsyntax.py`, which
  like the code lists is under the EUPL 1.2. Only 9 of the 756 have a unit
  test from their publisher, and those agree; the rest are held to the
  standard library's reading of the same paths.
- **An element is reported once** ([#11]). Where a published rule reports an
  element the reader does not hold, or one that is repeated, the reader's own
  finding about it is left out of the report.
- **The code list rules of the EN 16931 core** ([#10]): `BR-CL-01` to
  `BR-CL-26`, 23 rules, which makes 223 built and leaves only the rules about
  the UBL document itself. The lists are generated from the published rules
  by `tools/code_lists.py` and kept exactly as published. They are under the
  EUPL 1.2 and not this package's MIT: they are in one file,
  `rules/codelists.py`, with the licence text beside it, in the wheel too.
  Of the publisher's 48 unit test cases for them, 47 agree. The other is in
  a credit note with an invoice's line in it, which the reader does not hold
  and says so, and is counted apart.
- **The VAT category rules of the EN 16931 core** ([#9]): 98 rules in ten
  families, one to a category code (`BR-S`, `BR-Z`, `BR-E`, `BR-AE`, `BR-IC`,
  `BR-G`, `BR-O`, `BR-AF`, `BR-AG`, `BR-B`), which makes 200 built. They are
  one pattern with each family's differences named, and the differences are
  the published ones. All 587 of the publisher's unit test cases for them
  agree; three of the rules have no published case and rest on this
  project's tests. `BR-S-08`, `BR-AF-08` and `BR-AG-08` allow a taxable
  amount one unit of leeway and are published computing it as a double, so
  that one sum is done as a double here too. No amount is held as a float.
- **The plain business rules of the EN 16931 core** ([#8]): `BR-01` to
  `BR-65`, 58 rules on what a document must have in it, which makes 102 built.
  Each asks what its published test asks: some that an element has something
  in it, some only that it is there, which an empty element is. All 312 of
  the publisher's unit test cases for them agree. A reference told by its
  type code (the invoiced object, a credit note's project) that is written
  with no identifier is now held as having been there, so `BR-52` can ask it
  and the writer no longer drops it.
- **A rule engine, and the first 44 rules of the EN 16931 core** ([#3]): the
  calculation rules (`BR-CO-*`) and the rules on how many decimals an amount
  carries (`BR-DEC-*`). A rule is one function under its published identifier.
  A finding gives that identifier, the publisher's flag, where in the model
  it failed, a description in this project's words, and a link to the
  published rule; the publisher's wording is not reproduced. The arithmetic
  is XPath's, as the published tests have it: a tie rounds towards positive
  infinity, and a total that is absent equals nothing.
- **Every published rule listed, built or not** ([#3]): 979 for EN 16931, 165
  for Peppol BIS Billing 3.0.21 and 56 for XRechnung 3.0, by identifier and
  flag. A report says which ran and which did not, and a document's verdict
  is `invalid` or `not judged`. It is not `valid` while a fatal rule of its
  specification is unbuilt.
- **The rules held to their publishers' own unit tests** ([#4]). The EN 16931
  unit tests are in the repository, under their own licence, and are a test:
  1,137 cases, of which those for rules that are built all agree. A case
  for a rule that is not built is compared with nothing and never counted as
  agreeing, and `python -m tests.upstream` prints the counts.
- **The XRechnung test suite's UBL documents** ([#4]), under their own
  licence: its 39 valid documents are read with nothing to say, written back
  element for element and fail no built rule, and its Extension and CVD
  documents are refused by name.
- **Peppol's examples and unit tests are fetched, not carried** ([#4]),
  because Peppol does not allow them to be redistributed.
  `tools/fetch_peppol.py` fetches the files listed for the pinned commit and
  checks each against its git hash; the tests that need them are skipped
  without them, and nothing of Peppol's is in what is shipped.
- **A group with nothing in it is still there** ([#3]). An empty VAT breakdown
  is a VAT breakdown, an invoicing period with no dates is an invoicing
  period: the published rules ask whether they exist, so the model can say.

- **A model of the invoice as EN 16931 describes it** ([#2]): every business
  term under its own number (`BT-1` to `BT-165`), the groups that repeat as
  groups, and one model for an invoice and a credit note. Every amount,
  quantity, price and percentage is a `Decimal` made from the text as written,
  with the digits after the point kept as sent. There is no float.
- **A reader and a writer for UBL 2.1 `Invoice` and `CreditNote`** ([#2]),
  from one table of where each term sits. Read then written, a document is the
  same document: held to the seventeen UBL examples published with the EN
  16931 validation artefacts, element for element.
- **Nothing dropped in silence** ([#2]). An element or attribute the standard
  has no term for, an element that repeats where the standard has one, text
  among elements, and a number that is not a decimal are each a finding that
  names the place.
- **Refusals by name** ([#2]): what is not XML, anything with a DTD, a Cross
  Industry Invoice, any other UBL document, and any specification identifier
  other than Peppol BIS Billing 3.0 and XRechnung 3.0, with the XRechnung
  Extension and CVD identifiers named as such.

### Fixed

- **The lists of published rules were read as text, and were wrong by one
  rule each for Peppol and XRechnung.** One Peppol rule that is commented out
  in its source was listed (`PEPPOL-COMMON-R048`), and one XRechnung rule
  whose test has a `>` in it was missed (`BR-DEX-02`). They are read as XML
  now: 165 rules for Peppol and 56 for XRechnung. Neither is fatal, so no
  verdict was affected. Not in any release.
- The sample documents gave the buyer a GLN with a wrong check digit. Peppol's
  rule found it.
- The three sample documents named an item classification scheme, `CPV`,
  that is not in the code list. The code list rule found it.
- **A creditor identifier on the seller stays on the seller** ([#4]). `BT-90`
  has two places in UBL, the seller and the payee. It was written to the
  payee whenever the document had one, which moved it in a document that has
  a payee and keeps the identifier on the seller: the XRechnung test suite
  has one. Each value now notes if it was the payee's and is written back
  where it was read. Not in any release.

[#2]: https://github.com/rseufert/mock-einvoice/issues/2
[#3]: https://github.com/rseufert/mock-einvoice/issues/3
[#4]: https://github.com/rseufert/mock-einvoice/issues/4
[#8]: https://github.com/rseufert/mock-einvoice/issues/8
[#9]: https://github.com/rseufert/mock-einvoice/issues/9
[#10]: https://github.com/rseufert/mock-einvoice/issues/10
[#11]: https://github.com/rseufert/mock-einvoice/issues/11
[#16]: https://github.com/rseufert/mock-einvoice/issues/16
[#17]: https://github.com/rseufert/mock-einvoice/issues/17
[#18]: https://github.com/rseufert/mock-einvoice/issues/18
[#19]: https://github.com/rseufert/mock-einvoice/issues/19
[#23]: https://github.com/rseufert/mock-einvoice/issues/23
[#25]: https://github.com/rseufert/mock-einvoice/issues/25
[#27]: https://github.com/rseufert/mock-einvoice/issues/27
[#33]: https://github.com/rseufert/mock-einvoice/issues/33
[#34]: https://github.com/rseufert/mock-einvoice/issues/34
[#39]: https://github.com/rseufert/mock-einvoice/issues/39
[#41]: https://github.com/rseufert/mock-einvoice/issues/41
[#44]: https://github.com/rseufert/mock-einvoice/issues/44
[#57]: https://github.com/rseufert/mock-einvoice/issues/57
[#56]: https://github.com/rseufert/mock-einvoice/issues/56
[#58]: https://github.com/rseufert/mock-einvoice/issues/58
[#54]: https://github.com/rseufert/mock-einvoice/issues/54
[#53]: https://github.com/rseufert/mock-einvoice/issues/53
