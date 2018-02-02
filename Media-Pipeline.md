## _Introduction_

_A **MediaPipeline** is, at it's base, a generalized implementation of the Pipeline Processing design pattern. The_ _pipeline_
_pattern is defined as an algorithm in which data flows through a sequence of tasks or stages. You can think of_ _the_
_**MediaPipeline** in the same way. Media data (video, audio, metadata) flows from a media source through a_ _processing_
_pipeline and into a final bucket called a sink._

**_Before we continue lets get your familiar with some terms:_**

**_Term_** | **_Definition_**
---------- | ----------------
**_Source_** | _A Source is a producer of data._
**_Sink_**  | _A Sink is a consumer of data._
**_Transform_** | _A Transform is both a producer and consumer of data used to link pipeline Elements together._
**_Element_** | _A Sink, Source, or Transform._
