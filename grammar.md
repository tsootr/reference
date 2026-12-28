# Grammar (EBNF)

> **Frozen** in version 0.0.1 ([versions and stability](versions.md)). The parser in `bootstrap/crates/syntax` implements exactly this grammar, and every example of the documentation parses with it. From now on a change to the syntax is a deliberate language change: it is made here first, with the reason, and the parser, the formatter and the examples follow in the same change.

Notation: `X?` optional, `X*` zero or more, `X+` one or more, `( )` grouping, `|` alternatives, `'tok'` terminal. Newlines are whitespace (see [statement terminators](#statement-terminators)). `sep(X, S)` means `X (S X)* Option<S>`.

## Lexical

```ebnf
ident        = (letter | '_') (letter | digit | '_')* ;      (* ASCII *)
int_lit      = dec_lit | '0x' hex+ | '0o' oct+ | '0b' bin+ ; (* '_' allowed between digits *)
float_lit    = dec_lit '.' dec_lit exponent? | dec_lit exponent ;
duration_lit = (int_lit | float_lit) ('ns' | 'us' | 'ms' | 's' | 'm' | 'h' | 'd') ;   (* 'd' is exactly 24 hours, not a calendar day *)
char_lit     = "'" (char | escape) "'" ;
byte_lit     = "b'" (ascii_char | escape | byte_escape) "'" ;    (* a Byte; '\u{…}' only up to 7F *)
bytes_lit    = 'b"' (ascii_char | escape | byte_escape)* '"' ;   (* a Bytes value; '{' and '}' are ordinary characters *)
str_lit      = '"' (char | escape | interp)* '"'
             | '"""' (char | escape | interp | newline)* '"""'
             | 'r"' char* '"'
             | 'r"""' (char | newline)* '"""' ;
(* A '"""' or 'r"""' literal ends at the first '"""'. When a newline follows the opening
   quotes, the literal is multi-line: that newline is not part of the text, and the common
   indentation of its lines (including the line of the closing quotes) is removed. Otherwise
   it is a one-line literal. A raw literal ('r"…"', 'r"""…"""') has no escapes and no
   interpolation: '\' and '{' are ordinary characters. In the other literals, '{{' and '}}'
   are a literal '{' and '}', like the escapes '\{' and '\}'; a lone '}' is an error. *)
tagged_str   = ident str_lit ;                 (* sql"...", html"..." — the tag names a TemplateFormat (book chapter 15), which parses the contents *)
(* No space between the tag and the quotes. The literal tagged 're' is lexed as a raw literal:
   no escapes and no interpolation, so that '\d' and '{3}' keep their meaning in the pattern (std/regex). *)
(* Inside html"..." and xml"...", the format adds (std/html, std/xml; components and slots are HTML only):
   attribute   = name | name '=' (quoted_text | '{' expr '}') | ':for={' pattern 'in' expr '}' | ':if={' expr '}' | ':else' | '{..' expr '}'
   component   = '<.' path attribute* ('/>' | '>' content '</.' path '>')
   slot        = '<:' ident '>' content '</:' ident '>'                                        *)
interp       = '{' expr (':' fmt_spec)? '}' ;
fmt_spec     = '?' | '#?' | (char? ('<' | '>' | '^') digit+ | '0'? digit+)? ('.' digit+)? ('x' | 'X' | 'b' | 'o' | 'e')? ;
                                               (* not empty, without spaces; which types take which one: std/str *)
escape       = '\' ('n'|'t'|'r'|'0'|'\'|'"'|"'"|'{'|'}') | '\u{' hex+ '}' ;
byte_escape  = '\x' hex hex ;                   (* the byte with this value: b"\xE0"; not in text *)
comment      = '//' ... newline | '/*' ... '*/' ;   (* block comments nest *)
doc_comment  = '///' ... newline | '//!' ... newline ;
```

## Items

```ebnf
file         = import* item* ;
import       = 'import' path ('.' '{' sep(ident ('as' ident)?, ',') '}')? ('as' ident)? ';' ;
path         = '~' ('/' segment)* | segment ('/' segment)* ;   (* `~` = root of the current package *)
segment      = name (('.' | '-') name)* ;      (* no whitespace inside a segment: `github.com`, `my-lib` *)
name         = ident | keyword ;               (* a directory may be named like a keyword *)

item         = attribute* visibility? ( fn_decl | struct_decl | enum_decl | trait_decl
             | impl_decl | type_alias | const_decl | contract_decl | derive_decl | test_decl | bench_decl | fuzz_decl ) ;
visibility   = 'pub' ('(' 'pkg' ')')? ;
attribute    = '@' ident ('(' sep(attr_arg, ',') ')')?          (* one attribute *)
             | '@' '{' sep(attr_entry, ',') '}' ;              (* block: several attributes *)
attr_entry   = ident (':' ( '(' sep(attr_arg, ',') ')' | expr ))? ;   (* name / name: value / name: (args) *)
attr_arg     = (ident ':')? expr | ident ;                     (* `len: 1..100`, `"use X"`, `skip` *)

fn_decl      = 'comptime'? 'fn' name generics? '(' sep(param, ',')? ')' '->' type
               fails_clause? effects? where_clause? contract* fn_body ;   (* clause order is fixed *)
fn_body      = block | '=>' expr ';' ;               (* single-expression body, as in short closures *)
param        = ('comptime' | convention)? ident ':' type ('=' expr)? ;   (* comptime: value known at compile time, see book chapter 4 *)
convention   = 'mut' | 'own' ;
self_param   = convention? 'self' ;            (* first parameter of a method *)
fails_clause = 'fails' sep(type, ',') ;
effects      = 'with' sep(type, ',') ;
contract     = ('requires' | 'ensures') sep(clause, ',') ;
clause       = expr ('else' str_lit)? ;
contract_decl = 'contract' ident generics? '(' sep(self_param | param, ',')? ')'
               ( '=' clause ';' | '{' (clause ';')* '}' ) ;   (* params: default convention only *)
generics     = '<' sep(ident (':' bounds)? ('=' type)? | 'comptime' ident ':' 'Int', ',') '>' ;   (* length parameters: book chapter 9; a default only on a parameter of a trait or a function *)
bounds       = type ('+' type)* ;
where_clause = 'where' sep(type ':' bounds, ',') ;

struct_decl  = 'struct' ident generics? where_clause? ( '{' field_list '}' | '(' sep(type, ',') ')' ';' | ';' ) ;
field_list   = sep(field | invariant, ',') ;
field        = attribute* visibility? name ':' type ('=' expr)? ;
invariant    = 'invariant' clause ;

enum_decl    = 'enum' ident generics? '{' sep(variant, ',') '}' ;
variant      = attribute* (ident | 'none') ( '(' sep(vfield, ',') ')' )? ('=' int_lit)? ;   (* `none`: the variant of `Option` *)
vfield       = attribute* (name ':')? type ;

trait_decl   = 'capability'? 'trait' ident generics? (':' bounds)? '{' trait_item* '}' ;
trait_item   = fn_sig contract* (fn_body | ';') | 'type' ident (':' bounds)? ('=' type)? ';'
             | 'val' ident ':' type ('=' expr)? ';' | contract_decl ;

impl_decl    = 'impl' generics? (type 'for')? type effects? where_clause? '{' impl_item* '}' ;
impl_item    = attribute* visibility? (fn_decl | subscript_decl | 'val' ident ':' type '=' expr ';' | contract_decl | 'type' ident '=' type ';') ;
subscript_decl = 'subscript' '(' self_param (',' param)+ ')' '->' type block ;

type_alias   = 'type' ident generics? '=' type ';' ;
const_decl   = 'val' ident (':' type)? '=' expr ';' ;     (* module level: compile-time evaluated *)
derive_decl  = 'derive' ident '(' ident ':' 'Type' ')' '->' 'Impl'
               ('attrs' '{' sep(ident ':' type ('=' expr)?, ',') '}')? block ;

test_decl    = 'test' ( 'group' str_lit '{' (item)* '}'
                      | str_lit ('for' pattern 'in' expr ('where' expr)?)? effects? block ) ;
bench_decl   = 'bench' str_lit block ;
fuzz_decl    = 'fuzz' str_lit '(' sep(param, ',') ')' block ;
```

## Types

```ebnf
type         = base_type ('+' base_type)* ;         (* `A + B`: a value with both traits. In `bounds`, `+` separates the traits; no T? or T!E: Option<T> is spelled out, failure lives in `fails` *)
base_type    = path type_args?                       (* List<Int>, http.Router *)
             | '(' sep(type, ',')? ')'                (* tuple / unit *)
             | '[' type ';' expr ']'                  (* fixed array *)
             | 'fn' '(' sep(convention? type, ',')? ')' '->' type fails_clause? effects?   (* see "Error lists in function types" *)
             | 'Self' | 'Never' ;
type_args    = '<' sep(type | int_lit | ident | ident '=' type, ',') '>' ;   (* an int_lit or a constant name gives a length parameter; `Item = T` says what an associated type is, in the bounds of type parameters and `where` clauses, and in a trait used as a type; in expressions: see "Type arguments in expressions" *)
```

## Statements

```ebnf
block        = '{' stmt* expr? '}' ;                  (* trailing expr = the tail value *)
stmt         = (decl_stmt | assign | expr | defer_kw expr) ';'
             | block_like | defer_kw block | guard_stmt | item ;
block_like   = if_expr | match_expr | loop_expr | for_stmt | while_stmt
             | scope_expr | using_expr | select_expr | 'spawn' block | measure
             | system_block | block ;                    (* no ';' needed as a statement *)
decl_stmt    = ('val' | 'mut') pattern (':' type)? ('=' expr)? ;
assign       = (place | '_') assign_op expr ;           (* `_ = f();` discards a value; `_` takes only '=' *)
assign_op    = '=' | '+=' | '-=' | '*=' | '/=' | '%=' | '+%=' | '-%=' | '*%='
             | '&=' | '|=' | '^=' | '<<=' | '>>=' ;
guard_stmt   = 'guard' expr 'else' block ;
defer_kw     = 'defer' | 'errdefer' ;
```

## Expressions

```ebnf
expr         = 'try' expr ('context' str_lit)?
             | 'fail' expr
             | 'return' expr?
             | 'break' label? expr? | 'continue' label?
             | 'spawn' (expr | block)
             | 'comptime' expr                    (* includes `comptime assert(…)` and `comptime.embed_file(…)` *)
             | catch_expr ;
catch_expr   = binary ('catch' ( ident block | '{' match_arms '}' postfix_op* | binary ))* ;   (* arms may use type patterns *)
binary       = unary (binop unary)* ('is' pattern)? ; (* precedence: see operators.md *)
unary        = ('-' | '!' | '~' | '&') unary | postfix ;
postfix      = primary postfix_op* ( '.' 'spawn' expr )?
             | primary postfix_op* '.' 'spawn' block postfix_op* ;   (* `s.spawn work()` *)
postfix_op   = '.' ident | '.' int_lit | '?.' ident | '?.' int_lit | type_args
             | '(' args? ')' | '[' args ']' ;
args         = sep((ident ':')? expr, ',')
             | expr ',' pattern ','? ;                (* after `expect_err` and `expect_match` *)

primary      = literal | ident | 'self' | 'Self' | path
             | '.' ident ('(' args? ')')?                 (* contextual variant .Foo(..) *)
             | struct_lit | list_lit | map_lit | tuple | closure
             | if_expr | match_expr | loop_expr | for_stmt | while_stmt
             | scope_expr | timeout_expr | race_expr | select_expr | using_expr | quote_expr
             | measure | system_block | block ;

struct_lit   = path '{' sep(ident | name ':' expr | '..' expr, ',')? '}' ;
list_lit     = '[' sep(expr, ',')? ']'
             | '[' expr ';' expr ']' ;                (* fixed array of copies: [0; 32] *)
map_lit      = '[' ':' ']' | '[' sep(expr ':' expr, ',') ']' ;
closure      = 'fn' capture_list? '(' sep(convention? pattern (':' type)?, ',')? ')'   (* a pattern that matches every value *)
               ( '->' type fails_clause? block       (* full form: all types written *)
               | '=>' (expr | assign)                 (* short form: result inferred *)
               | fails_clause? block ) ;              (* the same with a block *)
capture_list = '[' sep(ident ('=' expr)?, ',') ']' ;

if_expr      = 'if' expr block ('else' (if_expr | block))? ;
match_expr   = 'match' '&'? expr '{' match_arms '}' ;
match_arms   = (pattern ('if' expr)? '=>' ((expr | assign) ',' | block_like ','?))* ;   (* last comma optional *)
label        = ident ':' ;
loop_expr    = label? 'loop' block ;
for_stmt     = label? 'parallel'? ('(' args ')')? 'for' ('mut')? sep(pattern, ',') 'in' ('own')? expr block ;
                                                      (* `for i, x in …` means `for (i, x) in …` *)
while_stmt   = label? 'while' expr block ;
scope_expr   = 'scope' ('as' ident)? block ;
timeout_expr = 'timeout' '(' expr ')' block ;         (* contextual: std/task *)
race_expr    = 'race' block ;                         (* contextual: std/task *)
measure      = 'measure' block ;                      (* contextual: inside a `bench` *)
select_expr  = 'select' '{' sep(select_arm, ',') '}' ;
select_arm   = (pattern '=' expr | 'after' '(' expr ')' | 'default') '=>' (expr | block) ;
using_expr   = 'using' sep(ident '=' expr, ',') block ;
system_block = '@' 'system' block ;                  (* a block in which system code is allowed; see the system layer *)
quote_expr   = 'quote' '{' quote_part* '}' ;
quote_part   = '{' expr '}'                           (* an insertion: no space after the '{' *)
             | '(' quote_part* ')' | '[' quote_part* ']' | '{' quote_part* '}'
             | (* any other token *) ;
```

## Patterns

```ebnf
pattern      = alt_pat ;
alt_pat      = sub_pat ('|' sub_pat)* ;
sub_pat      = (ident '@')? atom_pat ;
atom_pat     = literal | range_pat | '_' | ident
             | ident '(' sep(field_pat, ',') ')'       (* Variant(a, b) / some(x) / ok(v) / Rgb(r, g, b) *)
             | '.' ident ('(' sep(field_pat, ',') ')')?
             | path '{' sep(ident (':' pattern)?, ',') (',' '..')? '}'
             | ident ('.' ident)+                       (* a struct without fields, through its module *)
             | '(' sep(pattern, ',') ')'
             | '[' sep(pattern | '..', ',')? ']'
             | 'none'
             | 'mut' ident ;                          (* in `match &x`, `&x is …` *)
field_pat    = (name ':')? pattern | '..' ;
range_pat    = literal ('..=' | '..') literal ;
```

## Statement terminators

Newlines are whitespace everywhere (except inside `//` comments and `"""` strings). Statements are terminated by `;`, following the rules in [02 — Statements and semicolons](https://github.com/tsootr/book/blob/main/02-basics.md#statements-and-semicolons):

- `stmt` ends with `';'`, except block-like expressions and items that end with `}` (they need no `;` when used as statements);
- the last expression of a block, written without `;`, is the block's value (the tail);
- in a block of type `()`, the final `;` may be omitted;
- lists (fields, variants, arms, arguments, literals) use `,` with an optional trailing comma.

The grammar is therefore whitespace-insensitive. Code that loses or gains line breaks (through copy-paste, reflowing or streamed output from an AI tool) keeps its meaning.

## Ambiguity notes


- **Type arguments in expressions.** In type positions (after `:`, `->`, in `type`, `impl`, generic parameter lists, etc.) `<` always opens type arguments. In expression positions, after an identifier or a `.name`, the parser looks ahead for a balanced `<` … `>` that contains only type syntax and integer literals (for length parameters: `Simd<UInt8, 32>`). It treats that span as type arguments **if and only if** the token after the closing `>` is one of `(` `.` `{` `?.` `)` `]` `,` `;` or `}`. Otherwise `<` is the less-than operator. This is the rule C# uses. Two properties make it safe in Tsootr:
  - comparisons do not chain (`a < b > c` is already an error, see [operators](operators.md)), so `a < b > (c)` can never be a valid comparison expression;
  - explicit type arguments in expressions are rare, because signatures are fully annotated and inference usually supplies them (`u: User = try json.decode(text)`).

  The only remaining case is something like `f(a < b, c > (d))`. It parses as a generic call, and the linter (`ambiguous-angle`) asks for parentheses around the comparisons when that's what was meant: `f((a < b), c > (d))`.
- **`>>` in nested type arguments.** Inside type arguments, the lexer splits `>>` and `>>=` into separate `>` tokens (`Arc<Mutex<Store>>`). In an expression, two `>` that touch are a shift, and followed directly by `=` they are the assignment `>>=`. In `a < b >> (c)`, the token after the first `>` is another `>`, so `<` doesn't open type arguments.
- **`[` is never generic.** Square brackets are used only for list/map literals, indexing, capture lists and `[T; N]` array types.
- `{` after the head of `if`, `while`, `for`, `match`, `guard`, `using` and `select` arms, and after a contract clause, always starts the body, so struct literals in those positions need parentheses: `if p == (Point { x: 0, y: 0 }) { ... }`. The one exception: a `{ … }` group directly followed by another `{`, or in `using` by `, name =`, is a struct literal, as in `using Payments = Accepting {} { … }` and `using A = One {}, B = Two {} { … }`.
- **Where a block-like expression ends.** At the start of a statement or a match arm, a block-like expression (see `block_like`) ends at its closing `}`. The next line is a new statement or arm, even when it starts with `.` (`.Variant(…) => …`) or `-`. Only a `.name` or `?.name` written directly after the `}` on the same expression continues it, as in `spawn { … }.join()` and `x catch { … }.len()`. To use an `if` or `match` as an operand, write it after `=` or inside parentheses.
- **Error lists in function types.** In `fn(A) -> B fails E1, E2`, the list after `fails` or `with` goes on at each `,` unless the `,` is followed by `name:`, which starts the next parameter, or by a closing bracket: `fn apply(f: fn(Int) -> Int fails ParseError, n: Int)`.
- **`break` with a label or a value.** `break name` is parsed as a `break` with a value; names are resolved afterwards, and when `name` is the label of an enclosing loop it means the label. `continue` takes only a label.
- `!` stands before an operand (logical NOT) or in `!=`. There is no unwrap operator after an operand, and `!` never appears in types.
- `fn` followed by `(` or `[` in expression position starts a closure, and `fn` followed by an identifier starts a nested declaration. A short closure's `=>` body extends as far as possible (it ends at `,`, `)`, `;` or `}`).
- **`.spawn`.** `s.spawn work()` and `s.spawn { … }` start a task: the expression or the block follows the word. With a `(` directly after it, `spawn` is the name of a method: `cmd.spawn()`.
- `|` separates alternatives in a pattern, and is bitwise OR in an expression. After `is`, it belongs to the pattern ([operators](operators.md#-in-patterns)).
- `~` names the current package at the start of an import path, and is bitwise NOT in an expression.

## Changes since version 0

Version 0 was a draft of this grammar, from before version 0.0.1 of the language.

1. **Package names in import paths** (December 2026). A package is named by a URL-like path such as `github.com/tsootr/postgres` ([modules](modules.md#packages)), but version 0 allowed only plain names between the `/` of an import path, so importing such a package didn't parse. A segment may now join names with `.` or `-`, written without spaces. `.{` still starts the list of imported items, so `import a.b.{C};` imports `C` from the segment `a.b`.
2. **Defaults in traits** (December 2026). The core traits give defaults to a type parameter and to an associated type, `trait Add<R = Self> { type Output = Self; … }` ([built-in types](builtin-types.md#core-traits)), so that `impl Add for Money` needs neither. Version 0 had no syntax for either. A trait's type parameter may now have a default, `<R = Self>`, and so may an associated type in a trait, `type Output = Self;`.
3. **Keywords as names of functions and fields** (December 2026). [Keywords](keywords.md) let a keyword name a function, a method or a field, always used after `.` (`cmd.spawn()`, `opt.or(other)`), but version 0 accepted only an identifier in those declarations. A function and a field are now declared with `name`, which allows a keyword, and a struct literal or a pattern can give such a field a value: `Token { type: 1 }`. The variant `none` of `Option` is the one keyword allowed as the name of a variant, so that the standard library can declare `Option` in Tsootr.
4. **Capabilities on `impl` blocks** (December 2026). A trait's method doesn't mention the capabilities that one type needs, so version 0 had no way to write a `drop` that prints or a log sink that writes a file. An `impl` block may now have a `with` clause: `impl Drop for TempFile with Stdio { … }` ([capabilities](capabilities.md#implementations-that-need-capabilities)).
5. **Associated types in bounds** (December 2026). A function could ask for an iterator, but not for an iterator over `Int`, so `chain` couldn't say that both iterators give the same values. A bound may now say what an associated type is: `<I: Iterator<Item = Int>>` ([types](types.md#generics)).
6. **`s.spawn`** (December 2026). A function that receives a `Spawner` starts tasks with it ([concurrency](concurrency.md#tasks-and-scopes)), but version 0 had no syntax for that. `.spawn` followed by an expression or a block now starts a task.
7. **Associated types of traits used as types** (December 2026). The type `dyn Iterator`, now written `Iterator` (change 9), doesn't say what the iterator gives, so the result of `next` was unknown. `Iterator<Item = Int>` now says it ([types](types.md#dynamic-dispatch)). The grammar already accepted the form, and a rule refused it.
8. **Constants in traits** (December 2026). A trait may declare associated constants ([types](types.md#traits)), but version 0 required a value for each, so a trait couldn't leave it to the `impl`. `val LIMIT: Int;` is now allowed in a trait. In a trait and in an `impl`, the type of a constant is always written.
9. **No `dyn`** (December 2026). In version 0, the type of any value that implements `Shape` was `dyn Shape`, and `Shape` alone was an error where a type is expected. The name of the trait is now that type: `List<Shape>`, `A + B`, `Iterator<Item = Int>` ([types](types.md#dynamic-dispatch)). `dyn` is no longer a keyword.
10. **Patterns as arguments** (December 2026). The second argument of `expect_err` and `expect_match` is a pattern ([tests](testing.md#assertions)), but version 0 had only expressions there, so `.Taken(..)` and `_` didn't parse. What follows the first argument of a call of these two names is now read as a pattern.
11. **Symbols for logic and bits** (December 2026). `!`, `&&` and `||` replace the keywords `not`, `and` and `or`, which are ordinary names now. `~`, `&`, `|`, `^`, `<<` and `>>` replace the methods `bit_not`, `bit_and`, `bit_or`, `bit_xor`, `shl` and `shr` of the integer types ([operators](operators.md)). System code uses them all the time.
12. **Several struct literals in one `using`** (December 2026). A struct literal before the body of a `using` needed no parentheses, but one before a `,` did, so `using A = One {}, B = Two {} { … }` didn't parse. A `{ … }` group followed by `, name =` is now a struct literal too.
13. **A `subscript` has a parameter** (December 2026). Version 0 allowed `subscript(self)`, but `x[]` was never an expression, so nothing could use it. At least one parameter besides `self` is now required ([memory](memory.md#projections)).
14. **Any byte in a literal** (December 2026). `b"…"` and `b'…'` hold ASCII characters, and version 0 had no way to write another byte: `\u{e9}` in `b"…"` is the character, which takes two bytes. `\xE9` is now the byte with this value. It isn't allowed in text, where `\u{…}` says which character is meant. A byte literal takes `\u{…}` only up to `7F`.
