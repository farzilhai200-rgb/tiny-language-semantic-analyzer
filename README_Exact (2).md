# SEMANTIC ANALYZER

## FOR TINY LANGUAGE

        BACHELOR OF TECHNOLOGY
                         IN

COMPUTER SCIENCE & ENGINEERING

      Subject: Compiler Design (BTS50114)

                    Submitted By
                    GROUP 13

KUMKUM ROY BWU/BTS/24/416

PREM KUMAR BWU/BTS/24/413

F A R Z I L H AI BWU/BTS/24/415

PRITAM GHOSH BWU/BTS/24/414

        BRAINWARE UNIVERSITY
     COMPUTER SCIENCE & ENGINEERING

# Certificate

This is to certify that the Project Based Learning (PBL) report entitled
"Semantic Analyzer for Tiny Language" is a bonafide work carried out by
the students of Group 13, whose names and student codes are given on the
cover page, students of Bachelor of Technology in Computer Science &
Engineering, in partial fulfilment of the requirements of the subject
Compiler Design (Project Based Learning) at Brainware University. The
work was carried out under my supervision and guidance. To the best of
my knowledge, the report is the original work of the above students and
has not been submitted elsewhere for any othe r degree or diploma.

------------------------------------------------------------------------

Faculty Guide Head of Department Compiler Design Computer Science &
Engineering Department of CSE Brainware University Brainware University

# Acknowledgement

We express our sincere gratitude to our Compiler Design faculty for
guiding us throughout this Project Based Learning (PBL) activity. We
also thank the Department of Computer Science & Engineering, Brainware
University, for providing the laboratory facilities and the software
tools needed to design, implement and test our semantic analyzer.
Finally, we thank our team members, whose cooperation and shared effort
made this project possible.

# Abstract

Programs that are grammatically correct can still be meaningless: a
variable may be used without a declaration, a number may be assigned to
a true/false flag, or a condition may not be a condition at all. A
parser cannot see these mistakes, because t hey depend on meaning and
not on grammar. This project builds the semantic analysis phase of a
compiler for TINY, the small teaching language of Louden's textbook, in
a variant with explicit int and bool declarations. A regular-expression
lexer and a recursive-descent parser produce an abstract syntax tree. A
symbol table is then built from the declarations (pass 1), and a type
checker walks the tree and gives every expression a type attribute (pass
2). A flow check based on sets of assigned variables finds variables
that may be read before they receive a value. The analyzer reports 10
error classes and 2 warning classes with line numbers. A special error
type is attached to an undeclared name so that one mistake does not
trigger a chain of follow-up messages. The analyzer is written in Python
(about 293 lines including comments) and tested on six TINY programs
that contain 13 deliberately seeded faults: it reports all 13 with no
false alarms and no message on the two correct programs, while a
syntax-only check finds 0 of 13. A semantic checker without error
recovery reports 23 messages for the same faults, 10 of them spurious,
and one undeclared variable alone produces 8 messages instead of 1.
Keywords: Compiler Design, Semantic Analysis, TINY Language, Symbol
Table, Type Checking, Attribute Grammar, Error Recovery, Definite
Assignment.

# Table Of Contents And List Of Figures

1 Introduction 7 Worked Example: From Source Code to Diagnostics 2 Basic
Concepts Required 8 Testing, Output and Analysis 3 Real-Life Example:
Greenfield University Lab 9 Troubleshooting Guide 4 Requirement Analysis
10 Results, Advantages, Limitations, Future Scope 5 System Design 11
Conclusion 6 Implementation 12 References

*Fig. 1 Compiler phases and the stages of the analyzer* *Fig. 2 Type
attributes decorate the syntax tree* *Fig. 3 Symbol table and annotated
tree of the worked example* *Fig. 4 Diagnostics matrix and comparison
with other methods*

# 1. Introduction

## 1.1 Background

In a programming course every student writes the same kind of small
program, and most of the mistakes are not typing errors in the grammar
but mistakes of meaning: a variable name misspelled, a value of the
wrong kind stored in a variable, a condition written as a number. A
compiler's parser accepts all of these, because each line is built
correctly from the grammar. If they are not caught, they surface later
as crashes, silent garbage output or a failing code generator, far away
from the line that caused them. A teacher cannot read 120 submissions
line by line looking for such slips, and a student gets little help from
a message that appears only at run time.

A compiler already has a phase made for this job: semantic analysis. It
sits after parsing, keeps a symbol table of every declared name, and
checks that each use of a name agrees with its declaration. Each
expression receives a type, and the rules of the language decide where a
type is allowed. This idea is used in every real compiler, and it is
what this project impleme nts for TINY.

## 1.2 Problem Statement

To design and implement a semantic analyzer for the TINY language that
reads TINY source files, builds an abstract syntax tree and a symbol
table, checks declarations, types and the use of variables, and reports
every error and warning with its li ne number and an explanation,
without flooding the user with follow-up messages caused by a single
mistake.

## 1.3 Objectives

• Apply the front-end phases of a compiler (lexical analysis, syntax
analysis, semantic analysis) to a complete small language and build a
lexer and a recursive-descent parser for it. • Build a symbol table that
records the type, declaration line and every reference line of each
variable. • Check types with attribute rules: assign a type to every
expression and test it against the context. • Detect declaration errors,
type errors, a possible use before assignment, unused variables and
division by a constant zero. • Recover from errors with an error type so
that one mistake produces one message, and compare the analyzer with a
syntax-only check and with a checker without recovery.

## 1.4 Scope

The analyzer handles single-file TINY programs with two types (int and
bool), global variables, assignment, read, write, if-then-else and
repeat-until statements. It does not generate code, and it stops at the
first syntax error (the semantic phase needs a complete tree).
Procedures, nested scopes, arrays and real numbers are not part of TINY
and are discussed under future scope.

# 2. Basic Concepts Required

## 2.1 Phases of a Compiler

A compiler translates source code into target code in several phases
(Figure 1, top). Lexical analysis groups characters into tokens, syntax
analysis checks the grammar and builds a tree, and semantic analysis
checks the meaning of the program: declarations, types and the
consistent use of names. Intermediate code, optimisation and code
generation come after it and are not needed for this project: the
analyzer only decides whether the program is meaningful and explains
what is wrong.

*Figure 1: Compiler phases (top) and the stages of the semantic analyzer
(bottom)*

## 2.2 The TINY Language

TINY is the small teaching language of K. C. Louden's compiler textbook
\[2\]. The original language infers variables from thei r first
assignment; this project uses a variant with explicit declarations,
because without declarations there is nothing to ch eck an identifier
against. Comments are written in braces. The grammar, in EBNF, is:
program -\> { decl } stmts decl -\> ( "int" \| "bool" ) ID { "," ID }
";" stmts -\> stmt { ";" stmt } \[ ";" \] stmt -\> ID ":=" exp \| "read"
ID \| "write" exp \| "if" exp "then" stmts \[ "else" stmts \] "end" \|
"repeat" stmts "until" exp exp -\> conj { "or" conj } conj -\> cmp {
"and" cmp } cmp -\> simple { ( "\<" \| "=" ) simple } simple -\> term {
( "+" \| "-" ) term } term -\> factor { ( "\*" \| "/" ) factor } factor
-\> NUM \| "true" \| "false" \| ID \| "not" factor \| "(" exp ")"

Each rule of the grammar is also one method of the parser (Section 6.3),
and the nesting of the expression rules gives the usual operator
precedence: or binds weakest, then and, then comparison, then + and -,
then \* and /.

## 2.3 Lexeme, Token and Pattern

Term Meaning Example (from y := x + 12) Lexeme The actual character
sequence in the source y, :=, x, +, 12 Token A (class, lexeme) pair
produced by the lexer (ID, y), (ASSIGN, :=), (ID, x), (SYM, +), (NUM,
12) A regular expression describing all lexemes of one Pattern ID:
\[A-Za-z\_\]`\w*`{=tex}; NUM: `\d+`{=tex} class Token stream The ordered
list of tokens of a whole program 5 tokens for the statement above

## 2.4 Symbol Table

The symbol table is the memory of semantic analysis. It maps each
identifier to a record that holds its type, the line of its declaration
and the lines where it is referenced, so the same table answers three
questions: is this name declared, what is i ts type, and was it ever
used. A hash table (a Python dict) gives constant-time average lookup.
TINY has a single global scope, so one table is enough; a language with
blocks would keep a stack of tables.

## 2.5 Types of Semantic Errors

Code What is wrong Example Level E01 Identifier used but not declared
total := 5 (no declaration of total) Error E02 Identifier declared twice
int x; int x; Error E03 Assigned value has the wrong type ok := a + b
(int to bool) Error E04 Arithmetic on a non-int operand b + 1 where b is
bool Error Comparison operands of wrong or different E05 a \< true, or a
= b with int and bool Error types E06 Condition of if / until is not
bool if a then ... (a is int) Error E07 write of a non-int expression
write done (done is bool) Error E08 and / or / not applied to a non-bool
a and true (a is int) Error E09 read into a bool variable read flag
Error E10 Division by the constant zero write y / 0 Error W01 Variable
may be read before it is assigned y := x + 1 when x never received a
value Warning W02 Variable declared but never read int unused; Warning

Syntax errors (a missing semicolon, an unbalanced parenthesis, an
illegal character) belong to the lexer and the parser; they are reported
with their line number and stop the analysis, because the semantic phase
needs a complete tree.

## 2.6 Type Systems and Attribute Grammars

TINY has two types, int and bool. Type checking is described by an
attribute grammar: every expression node gets a synthesised attribute
type that is computed from the types of its children, and the context
compares it with what it needs \[3\]. Figure 2(a) shows the tree of a
correct statement and Figure 2(b) a wrong one. The attribute rules are:
Construct Rule (what must hold) Type of the node NUM, true, false none
int, bool, bool ID found in the symbol table (else E01) declared type of
the name e1 + e2, - , \* , / type(e1) = type(e2) = int (E04) int e1 \<
e2 type(e1) = type(e2) = int (E05) bool e1 = e2 type(e1) = type(e2)
(E05) bool e1 and e2, e1 or e2, not e1 operands are bool (E08) bool id
:= e type(id) = type(e) (E03) - if e / until e type(e) = bool (E06) -
write e, read id e is int (E07), id is int (E09) -

*Figure 2: Type attributes decorate the syntax tree: (a) a well-typed
assignment, (b) an assignment that violates the rule for :=*

## 2.7 Error Recovery: the error Type

If the checker reported every consequence of one mistake, a single
misspelled variable could produce a screen full of messages. The remedy
used here has two parts. First, an undeclared name is reported once and
then entered in the symbol table with the special type error, so later
uses of it are silent. Second, an operator that receives an operand of
type error does not complain about it but returns error itself, and an
assignment or condition that receives error does not complain either.
The type therefore spreads upward through the tree and is dropped at the
statement. Section 8.5 measures what happens when each part is removed.

## 2.8 Definite Assignment

A variable that is declared but never given a value holds garbage. The
analyzer tracks the set of variables that are certainl y assigned at
each point (a small data-flow analysis \[4\], as used for definite
assignment in Java \[8\]). The rules are: an assignment or read adds the
variable to the set; for an if statement the set after the statement is
the intersection of the sets after the two branches (a missing else
branch counts as a branch that changes nothing); a repeat body always
runs at least once, so its assignments count, and the until condition
sees the set after the body. A variable read when it is not in the set
gets warning W01, once per variable.

# 3. Real-Life Example: The Greenfield University Programming Lab

Imagine Greenfield University, where 120 first-year students submit the
TINY assignment "read n, add up the numbers 1 to n and say whether the
sum is large". Student A writes a correct program. Student B declares
count but writes cnt in an expression. Student C stores a number in a
true/false flag and uses an integer as an if condition. All three
programs are grammatically perfect. With a syntax-only check (what a
parser alone does), all three are accepted and the faults show up later,
if at all. In our experiment (Section 8) a syntax-only check accepted
all six test programs and found 0 of the 13 seeded faults. With semantic
analysis (our design) Student B immediately gets error E01: 'cnt' is not
declared with the line number, and Student C gets E03 and E06; the
analyzer found all 13 seeded faults and gave no message for the two
correct programs. The table links the idea to proofreading an essay.
Proofreading an essay (real life) Semantic analysis (this project)
Spell-checker flags a word that is not in the dictionary Undeclared
identifier (E01): name not found in the symbol table A glossary defines
the same term twice Redeclaration (E02): name already in the symbol
table "The table ran quickly": a verb that does not fit its subject Type
error (E03, E04, E06): operator or context does not fit the type Quoting
a source you have not read yet Use before assignment (W01): variable
read before it receives a value One misspelled name is flagged again at
every later mention Cascade of messages: avoided by the error type
(Section 2.7) Defined terms that are never used in the text Unused
variable (W02)

# 4. Requirement Analysis

## 4.1 Functional Requirements

(1) Read one or more TINY source files given on the command line. (2)
    Convert each file into tokens, discarding comments and white space,
    and build an abstract syntax tree. (3) Build a symbol table from the
    declarations and detect redeclarations. (4) Give every expression a
    type and check the ten error rules of Section 2.5. (5) Detect
    possible use before assignment and unused variables as warnings. (6)
    Print every diagnostic with file name, line number, code and
    explanation, sorted by line, a nd optionally print the symbol table.

## 4.2 Non-Functional Requirements

Speed: time linear in program size for lexing, parsing and type
checking. Robustness: an illegal character or a grammar error is
reported with its line number instead of crashing the tool.
Explainability: every message names the variable, the types involved and
the line. Quietness: one mistake gives one message. Portability: pure
Python 3 standard library, no external packages needed to run the
analyzer.

## 4.3 Hardware and Software

Python 3 (re, argparse, unittest, collections) is used for the lexer,
parser, symbol table, type checker, command -line tool and unit tests.
Matplotlib draws the diagrams, the annotated trees and the result charts
in this report. No special hardware is needed: an ordinary PC or laptop
runs the whole test suite in a fraction of a second.

# 5. System Design

## 5.1 Architecture

Every program passes through the same stages (Figure 1, bottom): 1 Lexer
(regex specification) and 2 Parser (recursive descent, builds the AST)
prepare the input. The semantic analysis proper has four stages: 3
Symbol table (pass 1 over the declarations), 4 Type check (pass 2 over
the statements, computing the type attribute), 5 Flow check (sets of
assigned variables, done during pass 2) and 6 Diagnostics (sorted
messages and the unused-variable scan). The two passes are kept separate
so that the symbol table is complete, and duplicate declarations are
reported, before the first statement is type-checked.

## 5.2 Lexical Specification

The lexer is driven by an ordered list of patterns joined into one
regular expression. The first pattern that matches at a po sition wins,
so the two-character token := is matched before any single character
could be. Class Pattern Action COMMENT {\[\^}\]*} (braces, may span
lines) Discard NUM `\d+`{=tex} Emit ID / KW \[A-Za-z\_\]`\w*`{=tex},
checked against 15 keywords KW if in the keyword table, else ID ASSIGN
:= Emit SYM ; , + - * / = \< ( ) Emit WS discarded; ERR raises a syntax
error with WS / ERR `\s`{=tex}+ / any other character the line number

## 5.3 Design Parameters

Parameter Value Reason The symbol table is complete, and duplicate
declarations are reported, before Number of passes 2 the first statement
is type-checked The error type stops one mistake from producing many
messages (Section Types int, bool, plus the internal type error 2.7)
Undeclared name Report once, insert with type error Later uses stay
silent; the cascade is removed Join rule at if Intersection of the
branch sets A variable is certainly assigned only if every path assigns
it Loop rule at repeat Body runs at least once Matches the semantics of
repeat-until Errors make the program invalid; warnings point to likely
mistakes in valid Severity 10 error codes, 2 warning codes programs
Switches recover, implicit, flow Allow the ablation study of Section 8.5
with the same code

## 5.4 Algorithm and Complexity

1 Lex: scan the source with the master regular expression, drop COMMENT
and WS tokens and record the line of every token. 2 Parse: recursive
descent, one method per grammar rule, producing a tree of nodes with a
line number. 3 Pass 1: insert each declared name in the symbol table;
report E02 on a duplicate. 4 Pass 2: walk the statements in order; for
every expression compute the type attribute bottom-up and compare it
with the context; record each reference line in the symbol table. 5
Flow: carry the set of assigned names through the statements, copy it at
branches and intersect it at joins. 6 Report: add W02 for names never
read, sort by line and print. Complexity. For a program with n tokens,
lexing, parsing and type checking each visit every token or node once,
so they take O(n) time with O(1) average symbol-table lookup. The flow
sets are copied at each if and repeat, which costs O(v) per copy for v
variables, so the worst case is O(n·v) (v is small in practice). Sorting
d diagnostics takes O(d log d). Section 8.7 measures the running time on
programs of up to 384,303 tokens.

# 6. Implementation

## 6.1 Methodology

The project was built in the order of the compiler pipeline and every
stage was tested before the next one was started: analy se requirements,
define the language, specify tokens, write the lexer, write the parser,
build the symbol table, add type checki ng, add the flow check, build
the test programs, write unit tests and experiments, and finally compare
the design variants. The complete program is tiny_semantic.py; the unit
tests (test_tiny.py), the experiments script and the six TINY test
programs are in the same project folder. The main parts are shown below.

## 6.2 Step 1: Lexer

TOKEN_SPEC is the lexical specification of Section 5.2. The loop uses
re.finditer, which scans from left to right and never revisits a
character; m.lastgroup tells which pattern matched. Keywords are
separated from identifiers after the match, and a n illegal character
raises a syntax error with its line number.

``` python
  KEYWORDS = {"int", "bool", "read", "write", "if", "then", "else", "end",
              "repeat", "until", "true", "false", "and", "or", "not"}

  # Ordered (name, regular expression) pairs - the lexical specification.
  TOKEN_SPEC = [
      ("COMMENT", r"\{[^}]*\}"),
      ("NUM",     r"\d+"),
      ("ID",      r"[A-Za-z_]\w*"),
      ("ASSIGN", r":="),
      ("SYM",     r"[;,+\-*/=<()]"),
      ("WS",      r"\s+"),
      ("ERR",     r"."),]
  MASTER = re.compile("|".join(f"(?P<{n}>{p})" for n, p in TOKEN_SPEC), re.S)
  Token = namedtuple("Token", "kind text line")
  def tokenize(src):
      toks, line = [], 1
      for m in MASTER.finditer(src):
          kind, text = m.lastgroup, m.group()
          if kind == "ID" and text in KEYWORDS:
              kind = "KW"
          if kind == "ERR":
              raise SyntaxErr(line, f"illegal character {text!r}")
          if kind not in ("COMMENT", "WS"):
              toks.append(Token(kind, text, line))
          line += text.count("\n")
      toks.append(Token("EOF", "<eof>", line))
      return toks
```

## 6.3 Step 2: Parser and Syntax Tree

Each node stores its kind, line number, an optional value, its children
and the type attribute that the checker fills in later. The expression
rules are written as one generic method, binary, that loops over the
operators of one precedence level and calls t he next level down; the
five precedence levels are one-line wrappers around it. Statement
parsing follows the grammar of Section \## 2.2 in the same way.

``` python
  class Node:
      """AST node; `type` is the synthesised attribute filled by the checker."""
      def __init__(self, kind, line, val=None, kids=()):
          self.kind, self.line, self.val = kind, line, val
          self.kids, self.type = list(kids),
  Noneclass Parser:
      # ... program(), stmts(), stmt() follow the grammar rule by rule ...
      def binary(self, ops, sub):
          left = sub()
          while self.peek().text in ops and self.peek().kind != "EOF":
              op = self.eat()
              left = Node("binop", op.line, op.text, [left, sub()])
          return left

      def factor(self):
          t = self.eat()
          if t.kind == "NUM":   return Node("num", t.line, int(t.text))
          if t.text in ("true", "false"): return Node("bool", t.line, t.text)
          if t.kind == "ID":    return Node("var", t.line, t.text)
          if t.text == "not":   return Node("not", t.line, None, [self.factor()])
          if t.text == "(":
              e = self.exp(); self.eat(")"); return e
          raise SyntaxErr(t.line, f"unexpected {t.text!r} in expression")
```

## 6.4 Step 3: Symbol Table and Pass 1

A Symbol stores the type, declaration line, reference lines and a used
flag. Pass 1 in analyse inserts every declaration and reports
redeclarations; lookup is used by pass 2 and implements the recovery
rule of Section 2.7: an undeclared name is reported, then inserted with
type error.

``` python
  class Symbol:
      def __init__(self, name, ty, line):

          self.name, self.type, self.decl_line = name, ty, line
          self.refs, self.used = [],
  Falseclass Analyzer:
      """recover: ERR type suppresses cascades; implicit: insert undeclared names;
      flow: definite-assignment warnings (switches exist for the ablation study)."""
      def __init__(self, recover=True, implicit=True, flow=True):
          self.recover, self.implicit, self.flow = recover, implicit, flow
          self.table, self.diags, self.warned = {}, [], set()
      def err(self, line, code, msg): self.diags.append(Diag(line, "error", code, msg))
      def warn(self, line, code, msg): self.diags.append(Diag(line, "warning", code, msg))
      def analyse(self, prog):
          *decls, body = prog.kids
          for d in decls:                                    # pass 1: declarations
              ty, name = d.val
              if name in self.table:
                  self.err(d.line, "E02", f"'{name}' redeclared (first declared at line "
                                          f"{self.table[name].decl_line})")
              else:
                  self.table[name] = Symbol(name, ty, d.line)
          self.block(body, set())                            # pass 2: type check
          for s in self.table.values():
              if s.decl_line and not s.used:
                  self.warn(s.decl_line, "W02", f"'{s.name}' is declared but never used")
          self.diags.sort(key=lambda d: (d.line, d.code))
          return self.diags
      def lookup(self, name, line):
          s = self.table.get(name)
          if s is None:
              self.err(line, "E01", f"'{name}' is not declared")
              if self.implicit:
                  s = self.table[name] = Symbol(name, ERR, None)
              else:
                  return Symbol(name, ERR, None)
          s.refs.append(line)
          return s
```

## 6.5 Step 4: Type Checker

exp computes the type attribute of an expression node bottom -up and
stores it in n.type. The helper need compares the operand types with the
required type and implements the error-type rule: if recovery is on and
an operand is of type error, it returns error without a message.

``` python
      def exp(self, n, assigned):
          k = n.kind
          if k == "num": n.type = INT
          elif k == "bool": n.type = BOOL
          elif k == "var":
              s = self.lookup(n.val, n.line)
              s.used = True
              if (self.flow and s.type != ERR and n.val not in assigned
                      and n.val not in self.warned):
                  self.warned.add(n.val)
                  self.warn(n.line, "W01", f"'{n.val}' may be used before it is assigned")
              n.type = s.type
          elif k == "not":
              t = self.exp(n.kids[0], assigned)
              n.type = self.need(n, BOOL, "E08", [t], BOOL)
          else:
              l, r = (self.exp(c, assigned) for c in n.kids)
              op = n.val
              if op in "+-*/":
                  n.type = self.need(n, INT, "E04", [l, r], INT)
                  if op == "/" and n.kids[1].kind == "num" and n.kids[1].val == 0:
                      self.err(n.line, "E10", "division by constant zero")
              elif op == "<":
                  n.type = self.need(n, INT, "E05", [l, r], BOOL)
              elif op == "=":
                  if self.recover and ERR in (l, r): n.type = ERR
                  elif l != r:
                      self.err(n.line, "E05", f"'=' needs operands of one type, found {l} and {r}")
                      n.type = BOOL
                  else: n.type = BOOL
              else:
                  n.type = self.need(n, BOOL, "E08", [l, r], BOOL)
          return n.type
      def need(self, n, want, code, types, result):
          """Check operand types; the ERR type propagates silently when recovering."""
          if self.recover and ERR in types:
              return ERR
          if any(t != want for t in types):
              self.err(n.line, code, f"operator '{n.val or 'not'}' needs {want} operands, "
                                     f"found {' and '.join(types)}")
          return result
```

## 6.6 Step 5: Statements, Flow Check and Driver

stmt checks the statements and carries the set of assigned variables;
the join at an if is the intersection of the two branch sets, and the
body of a repeat always counts. check runs the whole pipeline; main
(using argparse) prints the report shown in Section 8.3.

``` python
         def stmt(self, n, assigned):
             if n.kind == "assign":
                 ty = self.exp(n.kids[0], assigned)
                 s = self.lookup(n.val, n.line)
                 if s.type != ty and (not self.recover or ERR not in (s.type, ty)):
                     self.err(n.line, "E03", f"cannot assign {ty} to {s.type} variable '{n.val}'")
                 return assigned | {n.val}
             if n.kind == "read":
                 s = self.lookup(n.val, n.line)
                 if s.type == BOOL:
                     self.err(n.line, "E09", f"read needs an int variable, '{n.val}' is bool")
                 return assigned | {n.val}
             if n.kind == "write":
                 ty = self.exp(n.kids[0], assigned)
                 if ty != INT and not (self.recover and ty == ERR):
                     self.err(n.line, "E07", f"write needs an int expression, found {ty}")
                 return assigned
             if n.kind == "if":
                 self.cond(n.kids[0], assigned, "if")
                 a = self.block(n.kids[1], set(assigned))
                 b = self.block(n.kids[2], set(assigned)) if len(n.kids) == 3 else set(assigned)
                 return a & b
             if n.kind == "repeat":
                 after = self.block(n.kids[0], set(assigned))
                 self.cond(n.kids[1], after, "until")
                 return after
         def cond(self, e, assigned, what):
             ty = self.exp(e, assigned)
             if ty != BOOL and not (self.recover and ty == ERR):
                 self.err(e.line, "E06", f"'{what}' condition must be bool, found
  {ty}")def check(src, **opts):
      prog = Parser(tokenize(src)).program()
      an = Analyzer(**opts)
      return an, prog, an.analyse(prog)
```

# 7. Worked Example: From Source Code to Diagnostics

The program below has two mistakes. Line 4 uses z, which was never
declared, and line 5 stores an int in the bool variable ok. 1 int x, y;
2 bool ok; 3 read x; 4 y := x + z; 5 ok := y; 6 write x

Steps 1-2 (lex, parse): the lexer produces the tokens, for example line
4 gives (ID,y) (ASSIGN,:=) (ID,x) (SYM,+) (ID,z) (SYM,;); the parser
builds one assign node per statement. Step 3 (pass 1): the declarations
give the table entries x:int, y:int and ok:bool (lines 1 and 2). Step 4
(pass 2): the statements are checked in order, as traced in the table;
Figure 3 shows the annotated tree of line 4 and the final symbol table.
Step Node (line) Action Result 1 read x (3) x found, int; added to the
assigned set no message 2 x in x + z (4) x found, int, assigned type int
3 z in x + z (4) z not found: report E01; insert z with type error E01
at line 4; type error 4 + (4) operands int and error: error rule, no
message type error 5 y := ... (4) right side has type error: no E03, no
E04; y becomes assigned no message 6 y in ok := y (5) y found, int,
assigned type int 7 ok := y (5) type(ok) = bool, type(y) = int E03 at
line 5 8 end of pass 2 ok never read, W02 for the declaration of ok
(line 2) W02 at line 2

*Figure 3: Annotated tree of line 4 and the symbol table of the worked
example (z carries the type error)*

Result: three diagnostics, sorted by line: line 2 W02; line 4 E01; line
5 E03. A checker without error recovery would also report E04 at line 4
(operator '+' needs int operands, found int and error), 4 messages in
total for two real mistakes. The symbol table also shows the reference
lines of every variable (x is referenced on lines 3, 4 and 6).

# 8. Testing, Output and Analysis

## 8.1 Test Programs

Six TINY programs were written. t1 and t2 are correct programs (t2 is
larger and uses nested if, repeat, bool variables and logical
operators), so every message on them would be a false alarm. t3 to t6
each contain deliberately seeded faults, 13 in total, listed with their
line and code in the experiments script. Tokens and tree nodes are
counted by the tool itself. Tree Seeded File Class Description Tokens
faults nodes t1_factorial.tiny Valid Reads n and computes its factorial
with repeat-until 31 22 0 t2_nested.tiny Valid Sum 1..n, bool flags,
and, not, nested if-else 82 56 0 t3_undeclared.tiny Undeclared total is
used four times but never declared (1 root cause) 30 22 1 t4_types.tiny
Type errors int stored in bool, int as if condition, arithmetic on bool
35 22 3 redeclared x, unused variable, x read before assignment,
t5_decls.tiny Declarations 23 16 4 division by 0 undeclared cnt (twice),
if on an int, int stored in bool, write of a t6_mixed.tiny Mixed 38 25 5
bool, sum unassigned

## 8.2 Unit Test Output

test_arithmetic_on_bool ok test_lexer_drops_comments_and_spaces ok
test_assign_token_is_one_token ok test_logical_operators_need_bool ok
test_assign_type_mismatch ok test_missing_semicolon_is_syntax_error ok
test_comparison_and_equality_types ok test_parser_precedence ok
test_condition_must_be_bool ok test_read_into_bool_rejected ok
test_division_by_zero_and_unused ok test_redeclaration ok
test_error_type_suppresses_cascade ok test_undeclared_reported_once ok
test_illegal_character_is_syntax_error ok
test_use_before_assignment_and_branch_join ok test_keyword_vs_identifier
ok test_valid_program_has_no_diagnostics ok

Ran 19 tests in 0.007s OK

## 8.3 Program Output (command-line tool)

Command: python tiny_semantic.py (with no file names it analyses every
program in the samples folder; add --symbols to print the symbol table).
The complete output for the six test programs is: t1_factorial.tiny
tokens= 31 nodes= 22 symbols= 2 errors=0 warnings=0 t2_nested.tiny
tokens= 82 nodes= 56 symbols= 6 errors=0 warnings=0 t3_undeclared.tiny
tokens= 30 nodes= 22 symbols= 3 errors=1 warnings=0
t3_undeclared.tiny:5: error E01: 'total' is not declared t4_types.tiny
tokens= 35 nodes= 22 symbols= 3 errors=3 warnings=0 t4_types.tiny:6:
error E03: cannot assign int to bool variable 'ok' t4_types.tiny:7:
error E06: 'if' condition must be bool, found int t4_types.tiny:10:
error E04: operator '+' needs int operands, found bool and
intt5_decls.tiny tokens= 23 nodes= 16 symbols= 3 errors=2 warnings=2
t5_decls.tiny:2: warning W02: 'unused' is declared but never used
t5_decls.tiny:3: error E02: 'x' redeclared (first declared at line 2)
t5_decls.tiny:4: warning W01: 'x' may be used before it is assigned
t5_decls.tiny:5: error E10: division by constant zero

t6_mixed.tiny tokens= 38 nodes= 25 symbols= 4 errors=4 warnings=1
t6_mixed.tiny:5: error E01: 'cnt' is not declared t6_mixed.tiny:5:
warning W01: 'sum' may be used before it is assigned t6_mixed.tiny:7:
error E06: 'if' condition must be bool, found int t6_mixed.tiny:10:
error E03: cannot assign int to bool variable 'done' t6_mixed.tiny:11:
error E07: write needs an int expression, found bool

The symbol table of t6_mixed printed with --symbols (the name cnt was
inserted by the recovery rule and has type error): count int decl=2
refs=\[4, 6\] sum int decl=2 refs=\[5, 5, 7, 8\] done bool decl=3
refs=\[6, 10, 11\] cnt error decl=None refs=\[5, 6\]

## 8.4 Diagnostics Matrix and Comparison with Other Methods

*Figure 4: (a) diagnostics found in each of the six programs; (b)
syntax-only check and semantic variants compared with the seeded faults*

t1 and t2 give an empty column: no false alarms. Each seeded fault
appears exactly once in the matrix of the proposed analyzer, and the
counts agree with the seeded faults of every file (13 found, 0 spurious,
0 missed). Three methods were run on the programs. Syntax check only is
the lexer and parser without a semantic phase. Semantic, no recovery
uses the same type checker but has no error type and does not insert
undeclared names (switches recover=False, implicit=False). Semantic,
proposed is the full analyzer. A diagnostic is counted once per distinct
(line, code) pair. Program Seeded Syntax check only Semantic, no
recovery Semantic, proposed t3 (undeclared) 1 0 found 8 reported (7
spurious) 1 reported (0 spurious) t4 (types) 3 0 found 3 reported (0
spurious) 3 reported (0 spurious) t5 (decls) 4 0 found 4 reported (0
spurious) 4 reported (0 spurious) t6 (mixed) 5 0 found 8 reported (3
spurious) 5 reported (0 spurious) t1, t2 (valid) 0 0 found 0 reported 0
reported Total 13 0 of 13 23 reported (10 spurious) 13 reported (0
spurious)

A syntax-only check cannot find any of the faults, because every program
is grammatically correct. Without recovery the checker does find every
fault, but it adds 10 spurious messages: the single undeclared variable
of t3 is reported 8 times (fo ur uses of the name, then an assignment,
comparison, write and addition that fail only because the name has the
error type). The precision of the checker without recovery is 13/23 =
57%, of the proposed analyzer 13/13 = 100%; the recall of both is 100%.

## 8.5 Choice of Design: Ablation Study

                                                                                                                   All 6 programs: reported /

Variant (diagnostics reported, spurious in brackets) t3 t4 t5 t6
spurious / missed Proposed (all three switches on) 1 (0) 3 (0) 4 (0) 5
(0) 13 / 0 / 0 No implicit insertion (implicit=False) 4 (3) 3 (0) 4 (0)
6 (1) 17 / 4 / 0 No error-type suppression (recover=False) 5 (4) 3 (0) 4
(0) 7 (2) 19 / 6 / 0 Neither (naive checker) 8 (7) 3 (0) 4 (0) 8 (3) 23
/ 10 / 0 No flow check (flow=False) 1 (0) 3 (0) 3 (0) -1 4 (0) -1 11 / 0
/ 2

A number after a minus sign is the count of missed faults. Each design
choice has a clear effect. Without implicit insertion every later use of
an undeclared name is reported again (t3: 4 messages for one cause).
Without the error type the unknown name is treated like a real type, so
the surrounding assignment, comparison, write and addition fail too (t3:
5 messages). Without both the checker is naive (t3: 8). Without the flow
check nothing spurious appears, but the two use-before- assignment

warnings of t5 and t6 are missed. The proposed configuration is the only
one that is at once complete and quiet. The programs are few and written
by us, so this shows the effect of each choice, not a general error
rate.

## 8.6 Test Plan: Expected and Observed Results

No. Test Expected (E01@5 = code at line) Observed Lexer drops comments
and white 1 int x ; int x ; - pass space (int x; { c }) 2 Lexer reads
x:=1 as three tokens x := 1 x := 1 - pass 3 Precedence of 1 + 2 \* 3
root +, right child \* root +, right child \* - pass 4 t1 and t2
(correct programs) no diagnostics no diagnostics - pass t3: total used
four times, never 5 E01@5 E01@5 - pass declared 6 t4: three type errors
E03@6, E06@7, E04@10 E03@6, E06@7, E04@10 - pass 7 t5: declaration
faults W02@2, E02@3, W01@4, E10@5 W02@2, E02@3, W01@4, E10@5 - pass
E01@5, W01@5, E06@7, E03@10, E07@11 - 8 t6: five mixed faults E01@5,
W01@5, E06@7, E03@10, E07@11 pass Cascade check on t3: proposed vs 9 1
vs more than 1 1 vs 8 - pass naive

## 8.7 Running Time

To check the linear-time claim, programs with a growing number of
assignment statements over 50 variables were generated and analysed
(best of three runs, lexing, parsing and checking together; time
measured in the cloud container used to prepare this report, so absolute
values differ on other machines). Statements Tokens Time (ms) ms per
1000 tokens 1,000 6,303 11.7 1.86 4,000 24,303 43.5 1.79 16,000 96,303
204.5 2.12 64,000 384,303 1265.7 3.29

The cost per token stays between 1.8 and 3.3 ms per 1000 tokens while
the program grows 60 times, so the running time is close to linear; the
larger per-token cost of the biggest input is probably due to memory
allocation and was not investigated further.

# 9. Troubleshooting Guide

Symptom Likely cause How to check and fix A correct variable is reported
as not Spelling or letter case differs (TINY names are Print the symbol
table with --symbols and declared (E01) case-sensitive), or the
declaration is missing compare the names Error-type recovery or implicit
insertion switched Use the default Analyzer() settings; see Section One
typo gives many messages off 8.5 syntax error: expected ASSIGN, found
'=' = used for assignment; TINY assigns with := Write x := 1; the =
operator only compares syntax error: illegal character '{' A comment
opened with { but never closed Add the closing } E06 on if x then ...
where x is an int TINY has no truthiness; a condition must be bool Write
if x = 0 then or if x \< 1 then not a = b gives E08 and E05 not binds
tighter than =, so it is (not a) = b Write not (a = b) W01 although the
variable is assigned in Assigned in one branch only; the join is an
Assign in both branches or initialise before the if an if intersection
The variable is never read (assignment is not a W02 for a variable that
is only assigned Remove it, or use it in an expression or write use) The
tree cannot be built, so semantic analysis Nothing is reported after a
syntax error Fix the syntax error first, then run again does not run

A good strategy is to test bottom-up, in the order of the pipeline:
lexer output first, then the parse tree, then the symbol table, and
finally the type attributes and the diagnostics.

# 10. Results, Advantages, Limitations and Future Scope

## 10.1 Results

The analyzer reported exactly the seeded faults in all six programs (13
diagnostics: 10 errors and 3 warnings) and nothing on the two correct
programs. All 19 unit tests pass. A syntax-only check found 0 of the 13
faults; a semantic checker without error recovery found all of them but
reported 23 messages, 10 of them spurious, with the undeclared variable
of t3 alone producing 8 messages. The running time grows close to
linearly with the program size.

## 10.2 Advantages

Finds faults that a parser cannot see (undeclared names, wrong types,
missing initialisation). Quiet: one mistake gives one message, thanks to
the error type. Explainable: each message gives the line, the names and
the types involved. Small: about 293 lines of Python with no external
packages, built from standard compiler ideas (symbol table, attribute
grammar, data -flow sets). Fast: one pass per phase with constant-time
symbol lookup. Configurable: recovery and flow analysis can be switched
off to study their effect.

## 10.3 Limitations

• Only int and bool, one global scope, no procedures, arrays or real
numbers; the language is a teaching language. • The analyzer stops at
the first syntax error, so semantic faults in the same file are reported
only after it is fixed. • Only six programs were tested, all written by
us; the results show the effect of each design choice but are not a
general error rate. • The flow check is conservative and does not
evaluate conditions (a path that can never run still counts); division
is checked only for the literal 0. • With the error type, an expression
such as an undeclared name added to a bool is silent, so a second
mistake inside an already faulty expression is hidden until the first is
fixed. • No code is generated; the tool only reports diagnostics.

## 10.4 Future Scope

• Add types (real numbers, strings, arrays), procedures and nested
scopes with a stack of symbol tables. • Recover from syntax errors
(panic mode) so that syntactic and semantic errors are reported
together. • Evaluate constant expressions to find more divisions by zero
and conditions that are always true or false. • Generate three-address
code from the checked tree, completing the compiler. • Wrap the analyzer
in an editor plugin or a web page that underlines the faulty line while
the student types.

# 11. Conclusion

This project showed how the semantic phase of a compiler turns a
grammatically correct tree into a checked program. By building a symbol
table from the declarations, attaching a type attribute to every
expression and tracking which variables ar e certainly assigned, a short
Python program finds every seeded fault of six TINY programs, 13 in
total, which a syntax check cannot find at all. The experiments also
showed the value of error recovery: without the error type the same
faults produce 2 3 messages instead of 13, and the flow check is what
finds the use-before-assignment warnings. The project gave us hands-on
experience with lexical analysis, parsing, symbol tables, attribute
grammars and data-flow analysis, which are core ideas of the Compiler
Design subject.

# 12. References

\[1\] A. V. Aho, M. S. Lam, R. Sethi and J. D. Ullman, Compilers:
Principles, Techniques, and Tools, 2nd ed., Pearson, 2006. \[2\] K. C.
Louden, Compiler Construction: Principles and Practice, PWS Publishing,
1997 (the TINY language). \[3\] D. E. Knuth, "Semantics of context-free
languages", Mathematical Systems Theory, 2(2), 1968. \[4\] G. A.
Kildall, "A unified approach to global program optimization", Proc. ACM
POPL, 1973. \[5\] B. C. Pierce, Types and Programming Languages, MIT
Press, 2002. \[6\] A. W. Appel, Modern Compiler Implementation,
Cambridge University Press. \[7\] K. D. Cooper and L. Torczon,
Engineering a Compiler, Morgan Kaufmann. \[8\] J. Gosling, B. Joy, G.
Steele and G. Bracha, The Java Language Specification, chapter "Definite
Assignment", Oracle. \[9\] Python Software Foundation, documentation of
the re, argparse and unittest modules.
