# Case study offline search

Case study · [Context](../methodologies/index.md#examples)

**Paraphrased requirement.** No readers participated. A listener must be able to distinguish
identical headings by document, reach the chosen section and return to the same result.
If your copy lacks the offline guide, use the following checks on a local search prototype.

**Technical reconstruction.** This teaching summary follows the guide’s historical search
walkthrough. It covers one behavior. The early combined document reused a heading identifier.
A correct-looking link could open the wrong method. The lead chose a document name on each
link and required checking the destination through its opening sentence.

1. Name. Listen to each link alone. Removing the document name should fail this check even
   when both links still work.
2. Destination. Choose Quality Attributes. Its first rule bounds work. Architectural Constraints
   starts with distinct failure modes. Swapping targets should fail only the destination check
   when names and return points are intact.
3. Return. Use Back, Forward and Back again. The chosen result should regain focus.
   Review exposed lost focus on repeated visits. Retaining the return point addressed it.

The historical browser and speech checks measured different things. Neither established reader
preference. In the offline guide, open “How we built this search” and compare the seven
observations with these criteria. Try the same journey yourself before reading the results.
