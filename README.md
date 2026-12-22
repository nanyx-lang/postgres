# nanyx.postgres

A [PostgreSQL](https://www.postgresql.org) client for [Nanyx](https://github.com/nanyx-lang/nanyx), written in Nanyx over
the `Tcp` context a host provides: it runs under any host that provides `Tcp`, such as the console host and the HTTP
host under `nanyx run`. It speaks PostgreSQL's wire protocol, version 3.0, and signs in with SCRAM-SHA-256,
PostgreSQL's default, whose SHA-256, HMAC and PBKDF2 are written in Nanyx too. It is tested with PostgreSQL 17.

## Install

In a package:

```bash
nanyx install nanyx.postgres
```

A script names it in an `::install` line instead:

```nanyx
::install nanyx.postgres 0.3.0
```

## Use

Code that uses the database requires the `Postgres` context, and `withClient` provides it. A request handler under the
HTTP host that counts the people over an age:

```nanyx
::install nanyx.postgres 0.3.0
::host nanyx.http.host

module main

import nanyx.postgres/postgres as postgres & (Postgres, PostgresError, Result)

def settings = (
  host = "localhost"
  port = 5432
  user = "postgres"
  password = "postgres"
  database = "postgres"
)

def olderThan: [Async, Postgres] int -> #some(Result) | PostgresError = { age ->
  postgres.query("SELECT count(*) AS n FROM people WHERE age > $1", [#int(age)])
}

@entry
def main: [Async, Random, Tcp] Request -> Response = { _ ->
  match postgres.withClient(settings) { olderThan(40) }
    | #some(#some(result)) -> Response.text(200, "{result.rows}")
    | #some(#serverError(e)) -> Response.text(500, "{e.code}: {e.message}")
    | _ -> Response.text(503, "PostgreSQL isn't answering")
}
```

- `query(sql, parameters)` runs one statement, with its `$1`, `$2` and so on given as `Value`s, and gives a `Result`:
  its `columns`, its `rows` and its `command` tag. A parameter is sent apart from the statement, so it needs no quoting
  and can't change what the statement does.
- `execute(sql, parameters)` runs one and gives how many rows it inserted, changed or deleted.
- `script(sql)` runs several statements separated by `;`, with no parameters, such as a schema, in one transaction, and
  gives each one's result.
- `get(row, "name")` gives a column of a row.

`postgres.withClient(settings) { ... }` runs a function with `Postgres`, and gives what it gives as `#some`, or why there
is no connection. Under the HTTP host the connection is kept from one request to the next, so only the first connects
and signs in. Once the function is done, a transaction it left open is rolled back and the session's settings are
undone. A request that crashes closes its connection. The host lends at most 10 connections at once to the same server,
database and user, and a call that waits too long for one is `#timeout`, so do slow work that needs no database outside
the function.

`postgres.connect(settings)` opens a connection of its own and signs in, for a program that keeps one:
`postgres.using(client) { ... }` runs a function with `Postgres` over it, `parameter(client, "server_version")` gives what
the server said about itself, and `close(client)` ends the session. It needs `Random` for SCRAM's nonce, and the console
and HTTP hosts give it one.

### Two databases at once

A `withClient` within another hides the outer one's `Postgres`. Give what each database holds a context of its own, so
that a function's type says which it uses:

```nanyx
context Orders = (orderCount: [Async] int -> #some(int) | PostgresError)

def withOrders: [c, Async, Random, Tcp] ([c, Orders] () -> a) -> #some(a) | PostgresError = { body ->
  postgres.withClient(ordersSettings) {
    use Orders(
      orderCount = { person -> postgres.execute("SELECT id FROM orders WHERE person = $1", [#int(person)]) }
    ) in body()
  }
}
```

### TLS

`connect` encrypts the connection with TLS when the server offers it, as PostgreSQL's own clients do by default, but it
doesn't check the server's certificate. `connectWith(settings, tls)` chooses, as PostgreSQL's `sslmode` does:

| `tls`                       | `sslmode`     | Encrypted                        | Certificate checked                          |
| --------------------------- | ------------- | -------------------------------- | -------------------------------------------- |
| `#off`                      | `disable`     | never                            | no                                           |
| `#prefer`                   | `prefer`      | when the server offers it        | no                                           |
| `#require(#unchecked)`      | `require`     | always, or the connection fails  | no                                           |
| `#require(#system)`         | `verify-full` | always                           | against the authorities the system trusts    |
| `#require(#authority(pem))` | `verify-full` | always                           | against the certificates in `pem` only       |

A managed database whose certificate a provider's own authority signs is `#require(#authority(pem))`, with the
provider's certificate as PEM text. It needs compiler 0.89 or later, whose hosts provide TLS under `nanyx run`.

`withClientOver(settings, tls) { ... }` is `withClient` with such a choice. A connection secured one way is
never lent to a call that asks for another.

### Values and errors

A `Value` is `#null`, `#bool`, `#int`, `#float`, `#numeric` (its text), `#text`, `#bytes`, `#json` (its text) or
`#other(typeOid, text)`: a value of any other type, such as a `timestamptz` or a `uuid`, comes as the text PostgreSQL
writes it in, and goes as such a text with its type's OID, or as a `#text`, whose type PostgreSQL works out from the
statement.

Each function gives its answer, or why there is none as a `PostgresError`: `#connectionFailed` when the connection
couldn't be made or failed, `#serverError(e)` when PostgreSQL sent an error back, with its `severity`, SQLSTATE `code`
(such as `23505` for a repeated unique key), `message`, `detail` and `hint`, `#unsupportedAuthentication` when the
server asks to check the password in a way the client doesn't support, `#malformed` when what came back isn't the
protocol, `#closed` when the server closed the connection, `#timeout` when `withClient` waited too long for one, and
`#cancelled` in a cancelled task. None of them crashes the program, and a connection goes on after a statement's error.
After any other failure it is closed.

### What isn't supported yet

- **Client certificates.** A server that asks the client for a certificate of its own (`clientcert`) refuses it.
- **MD5 passwords.** A server that checks passwords with `md5`, which PostgreSQL has deprecated, is
  `#unsupportedAuthentication("md5")`. SCRAM-SHA-256, a password sent as it is, and `trust` work.
- **Passwords that need SASLprep.** A password is used as its UTF-8 bytes, which is what SCRAM asks for an ASCII one.
- `COPY`, `LISTEN`/`NOTIFY`, cancelling a running statement, and values in PostgreSQL's binary format.

## Testing without PostgreSQL

A test of code that requires `Postgres` can provide one of its own, which answers as the test needs:

```nanyx
@test
def `a person is counted` = {
  use Postgres(
    runQuery = { _, _ -> #some(columns = [], rows = [[("n", #int(1))]], command = "SELECT 1") }
    runScript = { _ -> #closed }
  )

  assert(olderThan(40) is #some(_))
}
```

To test signing in and the statements as they are sent too, `nanyx.postgres/fake` is a PostgreSQL in memory: `fake.serve(password, answer, body)` runs `body` under a `Tcp` whose
every connection it answers. It signs in a user with SCRAM-SHA-256 when the password is right, and answers each
statement with what `answer` gives for its text and parameters: rows, a command tag or an error. It agrees when a
client asks for TLS, which encrypts nothing in memory. It knows no SQL, so
code that uses the client is tested with no PostgreSQL running and no network:

```nanyx
::install nanyx.postgres 0.3.0

import (
  nanyx.postgres/fake as fake & (Answer)
  nanyx.postgres/postgres as postgres & (Value)
)

def answer: string, list(Value) -> Answer = { sql, parameters ->
  match sql
    | "SELECT name FROM people WHERE id = $1" -> #rows(["name"], [[#text("Ada")]])
    | _ -> #error("42601", "syntax error")
}

def remember: [Async, Console, Random, Tcp] () -> () = {
  def settings = (
    host = "localhost"
    port = 5432
    user = "ada"
    password = "secret"
    database = "app"
  )

  def found = postgres.withClient(settings) {
    postgres.query("SELECT name FROM people WHERE id = $1", [#int(1)])
  }

  match found
    | #some(#some(result)) -> println(result.rows)
    | other -> println(other)
}

fake.serve("secret", answer, remember)

-- [[(name, #text(Ada))]]
```

In a package's own tests, `fake.serve` works the same inside a `@test`. A test file that names `Tcp` in a signature
imports it with `import nanyx/tcp as (Tcp)`, since the test host's prelude doesn't bring it in.

## Tests

`nanyx test .` runs the package's tests, in `tests`, with no server: they check SHA-256, HMAC, PBKDF2 and SCRAM
against their standards' test vectors, the wire protocol and values, and the client against the fake. The test host
has no network, so the tests that need a real PostgreSQL are scripts, in `tests/live`: `tests/run.sh` runs each with
`nanyx run` and compares what it prints with its `.expected` file, as CI does:

```bash
docker run --rm -d -p 5432:5432 --name nyx-postgres -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_INITDB_ARGS=--auth-host=scram-sha-256 postgres:17 -c ssl=on \
  -c ssl_cert_file=/etc/ssl/certs/ssl-cert-snakeoil.pem -c ssl_key_file=/etc/ssl/private/ssl-cert-snakeoil.key
tests/run.sh
docker stop nyx-postgres
```

Without `POSTGRES_INITDB_ARGS`, the image trusts a connection from `localhost` with no password, so SCRAM isn't
tried.
