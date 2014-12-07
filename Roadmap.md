# Roadmap

## Version 1.0

Version 1.0 is expected to bring full ECMAScript 5.1 support as well as a better test suite and coverage. See [ECMAScript 5 support milestone](https://github.com/jswebtools/language-ecmascript/milestones/ECMAScript%205%20support) for the list of outstanding issues blocking this release. The most important are the new test suite (see #3, [Testing](https://github.com/jswebtools/language-ecmascript/wiki/Testing)) and fixing outstanding bugs in the parser (see #40, #47).

## Version 2.0

Versioning depends on whether there are any API breaking changes. The aim of this version is to increase the usability of the library by introducing a full quasi-quoter with anti-quotation (#15), simplifying the AST structure (#43), adding warnings and error recovery to the parser (#41 and #42) and a pretty printer cabable of producing minified JavaScript source as well as printing AST annotations in comments (#13).
