# Guideline on writing BEAM programs for Vortex

### LoopVertex

Unlike usual BEAM programs, Vortex has a special vertex for handling loops, to determine termination and to provide loop optimizations. In order to use this functionality, the BEAM application developer must wrap the transforms inside a loop with a single composite transform that extends Vortex's `LoopCompositeTransform` class. Examples can be found in the `AlternatingLeastSquare` and `MultinomialLogisticRegression` examples.

### Default types that BEAM codecs support

As shown in the [BEAM programming guide](https://beam.apache.org/documentation/programming-guide/#coders), below is the list of types that BEAM codecs support. This brings down serialization costs.

| Java Type |	Default Coder |
|-----------|-----------------|
| Double |	DoubleCoder |
| Instant |	InstantCoder |
| Integer |	VarIntCoder |
| Iterable |	IterableCoder |
| KV   |	KvCoder |
| List |	ListCoder |
| Map  |	MapCoder |
| Long |	VarLongCoder |
| String |	StringUtf8Coder |
| TableRow |	TableRowJsonCoder |
| Void |	VoidCoder |
| byte[ ] |	ByteArrayCoder |
| TimestampedValue |	TimestampedValueCoder |

