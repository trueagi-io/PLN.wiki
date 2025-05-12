Welcome to the PLN wiki!

## Usage

To interact with PLN in an example file `example.metta`, use the following function:

`!(Question $kb $queryTerm $steps))`

**$kb**: A tuple of sentences **(Sentence_1 ... Sentence_n)**

**Sentence_i**: `(Sentence ($Term (stv $Strength $Confidence) ($EvidenceID))`

**$Term**: The term of the item of knowledge

**$queryTerm**: The term the derived sentence should have

**$steps**: Maximum derivation search depth from premises

Then pass your example to run.sh:

`./run.sh example.metta`
