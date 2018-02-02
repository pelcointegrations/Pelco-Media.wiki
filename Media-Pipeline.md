## _Introduction_

_A MediaPipeline is, at it's base, a generalized implementation of the Pipeline Processing design pattern. The pipeline_
_pattern is defined as an algorithm in which data flows through a sequence of tasks or stages. You can think of the _
_MediaPipeline is the same way.  Media data (video, audio, metadata) flows from a media source through a processing_
_pipeline and into a final bucket called a sink._

_Before we continue lets get your familiar with some terms:_
- _**Source   :** A Source is a producer of data._
- _**Sink     :** A Sink is a consumer of data._
- _**Transform:** A Transform is both a producer and consumer of data used to link pipeline Elements together._
- _**Element  :** A Sink, Source, or Transform._