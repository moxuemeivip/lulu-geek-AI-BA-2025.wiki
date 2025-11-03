LangGraph Mermaid流程图：
---
config:
  flowchart:
    curve: linear
---
graph TD;
        __start__([<p>__start__</p>]):::first
        perception(perception)
        modeling(modeling)
        reasoning(reasoning)
        decision(decision)
---
config:
  flowchart:
    curve: linear
---
graph TD;
        __start__([<p>__start__</p>]):::first
        perception(perception)
        modeling(modeling)
        reasoning(reasoning)
        decision(decision)
        report(report)
        __end__([<p>__end__</p>]):::last
        __start__ --> perception;
        decision --> report;
        modeling --> reasoning;
        perception --> modeling;
        reasoning --> decision;
        report --> __end__;
        classDef default fill:#f2f0ff,line-height:1.2
        classDef first fill-opacity:0
        classDef last fill:#bfb6fc






---
config:
  flowchart:
    curve: linear
---
graph TD;
        __start__([<p>__start__</p>]):::first
        perception(perception)
        modeling(modeling)
        reasoning(reasoning)
        decision(decision)
        report(report)
        __end__([<p>__end__</p>]):::last
        __start__ --> perception;
        decision --> report;
        modeling --> reasoning;
        perception --> modeling;
        reasoning --> decision;
        report --> __end__;
        classDef default fill:#f2f0ff,line-height:1.2
        classDef first fill-opacity:0
        classDef last fill:#bfb6fc





---
config:
  flowchart:
    curve: linear
---
graph TD;
        __start__([<p>__start__</p>]):::first
        perception(perception)
        modeling(modeling)
        reasoning(reasoning)
        decision(decision)
        report(report)
        __end__([<p>__end__</p>]):::last
        __start__ --> perception;
        decision --> report;
        modeling --> reasoning;
        perception --> modeling;
        reasoning --> decision;
        report --> __end__;
        classDef default fill:#f2f0ff,line-height:1.2
        classDef first fill-opacity:0
        classDef last fill:#bfb6fc

---
config:
  flowchart:
    curve: linear
---
graph TD;
        __start__([<p>__start__</p>]):::first
        perception(perception)
        modeling(modeling)
        reasoning(reasoning)
        decision(decision)
        report(report)
        __end__([<p>__end__</p>]):::last
        __start__ --> perception;
        decision --> report;
        modeling --> reasoning;
        perception --> modeling;
        reasoning --> decision;
---
config:
  flowchart:
    curve: linear
---
graph TD;
        __start__([<p>__start__</p>]):::first
        perception(perception)
        modeling(modeling)
        reasoning(reasoning)
        decision(decision)
        report(report)
        __end__([<p>__end__</p>]):::last
  flowchart:
    curve: linear
---
graph TD;
        __start__([<p>__start__</p>]):::first
        perception(perception)
        modeling(modeling)
        reasoning(reasoning)
        decision(decision)
    curve: linear
---
graph TD;
        __start__([<p>__start__</p>]):::first
        perception(perception)
        modeling(modeling)
        reasoning(reasoning)
        decision(decision)
graph TD;
        __start__([<p>__start__</p>]):::first
        perception(perception)
        modeling(modeling)
        reasoning(reasoning)
        decision(decision)
        perception(perception)
        modeling(modeling)
        reasoning(reasoning)
        decision(decision)
        report(report)
        __end__([<p>__end__</p>]):::last
        __start__ --> perception;
        reasoning(reasoning)
        decision(decision)
        report(report)
        __end__([<p>__end__</p>]):::last
        __start__ --> perception;
        report(report)
        __end__([<p>__end__</p>]):::last
        __start__ --> perception;
        decision --> report;
        modeling --> reasoning;
        perception --> modeling;
        reasoning --> decision;
        report --> __end__;
        classDef default fill:#f2f0ff,line-height:1.2
        classDef first fill-opacity:0
        classDef last fill:#bfb6fc