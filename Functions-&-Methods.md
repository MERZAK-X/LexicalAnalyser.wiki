
## Deterministic Finite State Automaton

``` cs 
public static DFSA CreateInstance(string filename) 
``` 
- Creates a new Deterministic Finite State Automaton and returns it.
  - `filename` full path to the automaton's definition file.
<br>

``` cs 
private DFSA(string filename) 
``` 
- Deterministic Finite State Automaton private constructor.
  - `filename` full path to the automaton's definition file.
<br>

``` cs 
public void Print() 
``` 
> Displays all the Automaton's info to the `STDOUT`.
- Calls `ToString` method in a `Console.WriteLine` statement. 
<br>

``` cs 
public bool Analyse(string sourceCode) 
``` 
> Analyses a source code while displaying its `Lexemes (Lexical Units)` & `Tokens` one-by-one and each whether it is accepted or not.
- Returns `bool` indicating whether a `sourcecode : String` is accepted by the automaton's defined language.
  - `sourceCode` the source code the be analysed.
- Calls `Accepts` & `SplitToken` methods.
<br>

``` cs 
private int Accepts(string word)
``` 
> Examines a Lexeme's symbols transitions and returns the final state occurred, `0` if none (lexeme not accepted by the automaton's described language).
- Returns `int` final state of the given word, `0` if none.  
  - `word` lexeme or lexical unit.
<br>

``` cs 
private bool Accept(string word)
``` 
> Examines a Lexeme's symbols transitions and returns `true` if the Lexical Unit has a valid `endState`, otherwise returns `false`.
- Returns `bool` indicating whether the given word is accepted by the automaton's described language or not.
  - `word` lexeme or lexical unit.
<br>

``` cs 
public IEnumerable<string> SplitToken(string word)
``` 
> Splits a Lexical Unit or Lexeme to Lexemes if they contain OPERATORS. (call in `Analyse` `if (tokenId == 0 && word.Contains(_operators))`).
- Returns `IEnumerable<string>` that can be looped thru.  
  - `word` lexeme or lexical unit.
<br>

``` cs 
public override string ToString() 
``` 
> Returns all the Automaton's info as `String`.
- Returns `string` representation of Automaton.
<br>

***

<br>

## Transition

``` cs 
public Transition(int startState, char symbol, int endState) 
``` 
> Transition public constructor.
<br>

``` cs 
public override string ToString() 
``` 
> Returns `string` representation of Transition.
<br>

``` cs 
public bool Equals(Transition other) 
``` 
> Returns `bool` indicating whether `this` & `other` Transitions are equal.
<br>

``` cs 
public int σ(int? startState, char? symbol) 
``` 
> The Transition function.
- Returns `int` `nextstate`, `-1` if no next state was found.
<br>

``` cs 
public bool isΣ(int? startState, char? symbol) 
``` 
> Returns `bool` indicating whether the current Transition is the one the being looked for. (call in `TransitionsMap [] operator`) 
<br>

***

<br>

## Transitions Map : `List<Transition>`


``` cs 
public int this[int i, char c] 
``` 
> The Transition function, returns the next or final state from the given `i` state and `c` symbol, `-1` if no match is found.
- Returns `int` `nextstate`, `-1` if no next state was found.
<br>

``` cs 
public override string ToString() 
``` 
> Returns `string` representation of TransitionsMap (All its Transitions).
<br>

***

<br>

## Token


``` cs 
public Token(int tokenId, string value) 
``` 
> Token public constructor.
- Checks for Tokens that could not be described in TokenTypes Enum.
- Checks if the token has an accepted `final state != 0`.
<br>

``` cs 
public bool Accepted()
``` 
> Returns `bool` indicating whether the Token is accepted or not, based on the calculation in the constructor.
<br>

``` cs 
public override string ToString() 
``` 
> Returns `string` representation of Token.
<br>

***

<br>

## Tokens List : `List<Token>`


``` cs 
public bool Accepted()
``` 
> Returns `bool` indicating whether all the `Tokens` in the `TokensList` are accepted or not.
<br>

``` cs 
public override string ToString() 
``` 
> Returns `string` representation of TokensList (All its Tokens).
<br>

***

<br>

## Extentions


### Transitions Map

``` cs 
public static void AddIfNotExists(this TransitionsMap transitionsMap, Transition transition) 
``` 
> Adds a new Transition to the TransitionsMap if it doesn't already exist.
<br>

``` cs 
public static bool Has(this TransitionsMap transitionsMap, Transition transition) 
``` 
> Returns `bool` indicating whether a given `Transition` exists in the `TransitionsMap` or not.
<br>

<br>

### Token Type  : `enum`

``` cs 
public static TokenType GetToken(this TokenType tokenType, int tokenId) 
``` 
> Returns `TokenType` from a given `tokenId : int`.
<br>

<br>

### List

``` cs 
public static void AddIfNotExists<T>(this List<T> list, T item) 
``` 
> Adds a new `item : T` to the List if it doesn't already exist.
<br>

<br>

### String

``` cs 
public static bool Contains(this string @string, IEnumerable<string> predicates) 
``` 
> Returns `bool` indicating whether a string contains any of the `predicates`.

<br>

``` cs 
public static IEnumerable<string> Split(this string word, IEnumerable<string> separators)
``` 
> Returns `IEnumerable<string>` containing `subwords` found by splitting the given `word` using the given separators.

<br>