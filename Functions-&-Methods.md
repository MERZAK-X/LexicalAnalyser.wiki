## Deterministic Finite State Automaton
``` cs 
public static DFSA CreateInstance(string filename) 
``` 
- Creates a new Deterministic Finite State Automaton and returns it.
  - `filename` full path to the automaton's definition file.


``` cs 
private DFSA(string filename) 
``` 
- Deterministic Finite State Automaton private constructor.
  - `filename` full path to the automaton's definition file.


``` cs 
public void Print() 
``` 
> Displays all the Automaton's info to the `STDOUT`.
- Calls `ToString` method in a `Console.WriteLine` statement. 


``` cs 
public bool Analyse(string sourceCode) 
``` 
> Analyses a source code while displaying its `Lexemes (Lexical Units)` & `Tokens` one-by-one and each whether it is accepted or not.
- Returns whether a `sourcecode : String` is accepted by the automaton's defined language.
  - `sourceCode` the source code the be analysed.
- Calls `Accepts` & `SplitToken` methods.


``` cs 
private int Accepts(string word)
``` 
> Examines a Lexeme's symbols transitions and returns the final state occurred, `0` if none (lexeme not accepted by the automaton's described language).
- Returns `int` final state of the given word, `0` if none.  
  - `word` lexeme or lexical unit.


``` cs 
private bool Accept(string word)
``` 
> Examines a Lexeme's symbols transitions and returns `true` if the Lexical Unit has a valid `endState`, otherwise returns `false`.
- Returns `bool` representing whether the given word is accepted by the automaton's described language or not.
  - `word` lexeme or lexical unit.


``` cs 
public IEnumerable<string> SplitToken(string word)
``` 
> Splits a Lexical Unit or Lexeme to Lexemes if they contain OPERATORS. (call in `Analyse` `if (tokenId == 0 && word.Contains(_operators))`).
- Returns `IEnumerable<string>` that can be looped thru.  
  - `word` lexeme or lexical unit.


``` cs 
public override string ToString() 
``` 
> Returns all the Automaton's info as `String`.
- Returns `string` representation of Automaton.

