# Secrets in responses

A successful response must not hand a secret to its caller. The invariant
`sensitive_data_exposure` (category `security`, severity `high`) judges the keys
of every `2xx` JSON body by **two rules**, each an oracle of its own in
`runtime/oracles/security/sensitive_data.py`:

| Rule | Oracle | Finds | Rule id |
| --- | --- | --- | --- |
| An undeclared secret | `SensitiveDataOracle` | a secret-looking key the object holding it does not declare | `response.<key>` |
| A stored secret | `StoredSecretOracle` | derived or private material the server keeps for itself, **declared or not** | `stored_secret.response.<key>` |

Both read a key by its **name**, at any depth of the body, the elements of an
array included. Neither ever logs, stores or reports a value: the finding's
`observed` lists the RFC 6901 pointer of every matching key, in order of
appearance, its `location` is the whole body, and its rule names the first key.
Findings group by rule id, so one response can give a finding of each rule, and
one endpoint gives one finding per key. The decision behind the second rule is
[ADR-232](adr/findings.md#adr-232).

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

## Where to change what { #where-to-change }

| To change | Where |
| --- | --- |
| The names of a stored secret | `is_stored_secret_name` and the word tables above it, `shared/sensitive_names.py` |
| The names of a secret-looking key | `is_sensitive_field_name`, same file |
| What counts as a masked value | `_MASK_CHARACTERS`, `runtime/oracles/security/sensitive_data.py` |
| When each rule judges | `_judges_undeclared`, `_judges_stored`, same file; their registration in `runtime/oracles/builtin.py` |
| The summary sentence | `core/.../services/finding_summary/sentences/security.py` |
