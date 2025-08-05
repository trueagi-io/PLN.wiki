Welcome to the PLN wiki!

## Run example file

Running an example (the famous Tuffy Smokes) from the example folder of the repository:

```metta Smokes.metta```

## Import to MeTTa code

Import it to your code via the import mechanisms of your MeTTa interpreter.

```
!(import! &self PLN)
```
Then, in order to compile a fast instance with some prior concepts and implications, execute

```
!(PLN.Init (kbstatic))
```

as in the example files.

## Usage

To interact with PLN in your MeTTa code, use the following function:

`!(PLN.Query $kb $queryTerm $steps $queuesize))`

**$kb**: A tuple of additional sentences **(Sentence_1 ... Sentence_n)** not known at compile-time.

**Sentence_i**: `(Sentence ($Term (stv $Strength $Confidence) ($EvidenceID))`

**$Term**: The term of the item of knowledge

**$queryTerm**: The term the derived sentence should have

**$steps**: Maximum derivation search depth from premises

**$queuesize**: Size of attention buffer used for inference control

**$EvidenceID**: Running ID, so for `Sentence_i` assign evidence ID **i**. Except if one knows 2 inputs are statistically dependent, one can give them the same ID to increase the accuracy of the uncertainty reasoning.

Once this call is formulated your PLN call from your MeTTa code is complete.
