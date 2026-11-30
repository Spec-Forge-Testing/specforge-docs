# Secrets in responses

A successful response must not hand a secret to its caller. The invariant
`sensitive_data_exposure` (category `security`, severity `high`) judges every
`2xx` by **four rules**, each an oracle of its own in `runtime/oracles/security/`:

| Rule | Oracle | Finds | Rule id |
| --- | --- | --- | --- |
| An undeclared secret | `SensitiveDataOracle` | a secret-looking key the object holding it does not declare | `response.<key>` |
| A stored secret | `StoredSecretOracle` | derived or private material the server keeps for itself, **declared or not** | `stored_secret.response.<key>` |
| A password field | `PasswordFormatOracle` | a field a schema of the endpoint declares `format: password`, returned holding a secret | `format_password.response.<key>` |
| Another identity's credential | `ForeignCredentialOracle` | a credential of another identity of the run, returned to its caller | `foreign_credential` |

The first three read a key by its **name** or its declared format, at any depth of
the body, the elements of an array included. None ever logs, stores or reports a
value: the finding's `observed` lists the RFC 6901 pointer of every matching key,
in order of appearance, its `location` is the whole body, and its rule names the
first key. Findings group by rule id, so one response can give a finding of each
rule, and one endpoint gives one finding per key. The decision behind the second
rule is [ADR-232](adr/findings.md#adr-232). `vocabulary.invariants` says all four
in the invariant's `summary`.

## An undeclared secret { #undeclared }

A key is secret-looking when `is_sensitive_field_name` (`shared/sensitive_names.py`)
says so: a known credential (`password`, `token`, `api_key`, `session_id`, ...),
or a word holding a secret stem, outside a count, a cursor or a session attribute
(the full predicate is on [Findings](findings.md#redaction)). It is a finding when
the object that holds it does not declare it. The rule judges every `2xx` whose
status declares a body schema, and the `2xx` to a poisoned request whether or not
one is declared. A plaintext password the schema declares is left to the schema:
the API said it would return it.

## A stored secret { #stored }

Some material is never meant to leave the server, whatever its schema says: a
password hash, the salt beside it, a private or signing key. Declaring it in the
response schema documents the leak; it does not make it safe. A `2xx` that
returns such a key is a finding **even when the schema declares it**.

**When it judges.** Any `2xx` of an endpoint that declares a response contract,
whether that status declares a body or not, under a caller the endpoint admits.
A `4xx` or `5xx`, and an endpoint without a response contract, are never judged.

**Which names.** `is_stored_secret_name` splits the name into words at `_`, `-`,
a change of case and digits, compares them case-insensitively, and accepts:

| A name holding | Accepted | Not accepted |
| --- | --- | --- |
| A password word (`password`, `passwd`, `passphrase`, `passcode`, `pwd`) or `pin` next to `hash`, `digest` or `salt`, in either order | `password_hash`, `passwordDigest`, `pwd_salt`, `pin_hash`, `hash_password` | `password`, `pin`, `password_policy` |
| `key` followed by `hash`, `digest` or `salt`, with nothing before it or one of `api`, `access`, `secret`, `client`, `auth` | `key_hash`, `api_key_hash`, `clientKeyDigest` | `cache_key_hash`, `public_key_hash` |
| `hashed` or `encrypted` followed by a password word | `hashed_password`, `encryptedPwd` | `hashed_id` |
| A name ending in `private`, `signing`, `encryption`, `master` or `hmac` followed by `key` or `keys`, optionally with `pem` after | `private_key`, `signingKey`, `jwt_signing_key`, `master_keys`, `privateKeyPem` | `public_key`, `api_key`, `private_key_id` |

A name written as one word with no case change (`passwordhash`) has no words to
pair and is not a stored secret; it is still secret-looking for the undeclared
rule. A plaintext password or a token is no stored secret: it is a credential the
API may hand out on purpose, judged only when undeclared.

**Which values.** The rule's one look at a value is its type. It counts only a
non-empty string that is not made solely of mask characters (`*`, `•`, `●`, `x`,
`X`, `-`, `#`): `"********"` or `"xxxx"` says the server masked the secret, and
`null`, a number, a boolean, an array, an object or `""` holds none.

```json
{"id": 7, "email": "ana@example.com",
 "password_hash": "$2b$12$R9h/cIPz0gi.URNNX3kh2OPST9/PgBkqquzi.Ss7KIUgO2t0jWMUW"}
```

Against a schema that declares all three keys, this body gives the finding
`sensitive_data_exposure` with rule `stored_secret.response.password_hash` and
`observed` `["/password_hash"]`. Its summary reads that the endpoint returned *a
stored secret field*.

## A password field { #password-format }

A schema that declares a field `format: password` says the value is a password. A
`2xx` that hands it back is a finding, whatever the field is called
(`pin`, `passphrase`, `secret_answer`).

**Which fields.** Every field a schema of the endpoint declares `format: password`,
at any depth, a union branch of that format included: in a response schema, and in
the request's schema too, so a sign-up that takes `{"pin": ...}` and returns it is
caught even when its response schema forgets the format.

**When it judges.** Any `2xx` of an endpoint that declares a response contract,
under a caller the endpoint admits. It counts a value as a stored secret's rule
does: a non-empty text not made only of mask characters.

**One finding per field.** A field one of the name rules above already flags is
left to that rule, so the same key is never reported twice. The rule is
`format_password.response.<key>`, its `observed` the pointers of every such field.

The same fields are **redacted** (`***`) wherever a field the contract declares
sensitive is: in a finding's reproducer and evidence, in an unconfirmed finding's
`observed_payload`, and in a replay's `exchange`
([Findings](findings.md#redaction)).

## Another identity's credential { #foreign-credential }

The run knows the credential of every identity it sends as: the headers declared
in the identities file, and the tokens each login issued. It already withholds
them from what it reads ([Secrets a run knows](run-secrets.md)). A `2xx` of an
endpoint that declares a response contract that returns its caller the credential of **another** valid identity, one the caller
neither holds nor sent, is a finding: `GET /users/2` under `staff` answering with
the session token of `owner`.

| Field | Value |
| --- | --- |
| `rule_id` | `foreign_credential` |
| `observation.observed` | The labels of the identities whose credential the answer shows, sorted |
| `observation.location` | `{scope: caller, path}`, the caller's label |

The credential itself is never shown: it stays withheld (`***`) in the evidence,
as before. An anonymous request is never judged by this rule, and neither is an
answer that only echoes what its own request sent: a caller that sent another
identity's secret, or a reference to it, is not given it.

## Where to change what { #where-to-change }

| To change | Where |
| --- | --- |
| The names of a stored secret | `is_stored_secret_name` and the word tables above it, `shared/sensitive_names.py` |
| The names of a secret-looking key | `is_sensitive_field_name`, same file |
| What counts as a masked value | `_MASK_CHARACTERS`, `runtime/oracles/security/sensitive_data.py` |
| When each rule judges | `_judges_undeclared`, `_judges_stored`, `_returned_passwords`, same file; their registration in `runtime/oracles/builtin.py` |
| Which fields a schema declares a password | `models/runtime/password_fields.py` |
| Whose credential an answer shows | `ForeignCredentialOwners`, `runtime/sessions/foreign_owners.py`; the oracle in `runtime/oracles/security/foreign_credential.py` |
| The summary sentence | `core/.../services/finding_summary/sentences/security.py` |
