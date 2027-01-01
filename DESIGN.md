# Lisa: design summary

This is a summary of Lisa's design and the research basis for each design decision. It covers v0.1.16, the current release. The README describes Lisa's behavior from the learner's side.

**Terminology.** An *element* is a knowledge component, and learners see it as a topic. A *question* is an assessment item, and each wrong option is a distractor. A *level* is the learner's estimated proficiency on one element. The *tutor* is the host language model acting under Lisa's playbook. The *server* is Lisa's MCP server, which holds the learner record.

## 1. Purpose and principles

Lisa is an AI tutor for adult self-directed learners. The learner names a topic, and Lisa generates a course, delivers it in sessions, assesses the learner after each lesson and maintains a record of demonstrated proficiency.

The architecture separates generation from measurement. The language model generates instruction, adapts it to the learner and authors assessment items. A deterministic server stores the learner record, selects items, scores responses and computes proficiency. Language models are suited to the first set of tasks and are unreliable at the second, so the second is kept out of the model's control.

Four principles follow.

- **Proficiency is computed only from scored evidence.** The tutor's judgment of the learner does not change a level.
- **Derived values are never stored.** Levels and review dates are recomputed from the evidence on every read.
- **Evidence is append-only.** Events are added to the log and are never edited or deleted.
- **Instruction and assessment share one specification.** A lesson and its items are generated from the same objectives and the same catalog of known errors.

## 2. Learning-science foundations

The table pairs each design decision with the principle behind it and its source. These are the findings Lisa is built on. They are not results Lisa has demonstrated, and Lisa's own outcomes are not yet measured (see Evaluation).

| Design decision | Principle | Source |
| --- | --- | --- |
| Each lesson ends in a scored quiz. Reviews assess before they re-teach. | Retrieval practice improves long-term retention more than restudy (the testing effect). | Roediger & Karpicke (2006) |
| Reviews are scheduled at increasing intervals. | Distributed practice improves retention compared with massed practice. | Cepeda et al. (2006) |
| Every incorrect response is followed by instruction targeted at the error, and the element returns for review. | Mastery learning uses corrective feedback until a mastery criterion is met. | Bloom (1984) |
| Content is decomposed into elements linked by prerequisite relations. | Learning is acquired as discrete knowledge components. | Koedinger, Corbett & Perfetti (2012) |
| After repeated errors, the tutor checks prerequisites to locate the one the learner lacks. | A learner's knowledge state is a subset of a domain ordered by prerequisite relations. | Doignon & Falmagne (1985) |
| Every element's explanation includes a worked example. | Studying worked examples reduces cognitive load for novices compared with unguided problem solving. | Sweller & Cooper (1985) |
| Instructional support is reduced as the learner shows prior knowledge. | Guidance that helps novices can impair learning for more knowledgeable learners (the expertise reversal effect). | Kalyuga et al. (2003) |
| With practice on, the learner attempts a procedure's or a composite's problem before instruction. | Problem solving before instruction can improve conceptual understanding and transfer (productive failure). | Kapur (2008) |
| Hints are given one at a time, from the incorrect step through its prerequisites. | Tutoring support is effective when it is contingent on the learner's need (scaffolding). | Wood, Bruner & Ross (1976) |
| Each distractor corresponds to a cataloged misconception. | Misconception-based distractors make item responses diagnostic. | Sadler (1998) |
| The learner model, the evidence rules and the items derive from the same element objectives. | Assessment design links a student model, an evidence model and task models in one evidentiary argument. | Mislevy, Steinberg & Almond (2003) |

## 3. Knowledge structure

Lisa maintains its own domain taxonomy of 26 domains, shown to learners as content areas, and 176 subjects. Published standards are used to check the taxonomy for coverage gaps. They do not determine its structure.

The element is the unit Lisa teaches, assesses and tracks. An atomic element is a fact, concept, procedure or disposition. A composite element defines one operation over other elements, such as estimating a bond fund's price change when interest rates change. Each element has objectives, a catalog of known errors and an explanation with a worked example. v0.1.16 ships 753 elements for Personal Finance, Artificial Intelligence, Mathematics, and Business and Work. For other subjects, the tutor authors the elements a course needs.

In Artificial Intelligence and Personal Finance, a claim about a law, a figure, a research finding or how something works is checked against an authoritative source, which the element records with the date it was last checked. An element whose facts change over time is marked, so that it is checked again.

Some elements and terms carry a picture, where an objective works on it or where it holds a spatial relation. The model is given the picture's description, never the picture, and the learner sees the picture as a card at the step that uses it. A picture with variables is drawn with a question's values, or the tutor's own when teaching. An element that describes one place's rules, such as US income tax, names its jurisdiction, and where the learner has given theirs, the tutor and the session's card say when a course or session describes another place's rules.

A course is generated from a topic the learner names. It consists of units, each designed for one sitting, and each unit states what the learner will be able to do after it. The course is built for the learner's stated purpose, and a learner may keep a background, such as their occupation, on their device for later courses.

## 4. Evidence and proficiency

Each learner has an append-only evidence log. Only scored quiz responses count as evidence. In-lesson checks, hints and practice problems are instruction and produce no evidence. The server scores every response, not the model. An item has lettered options, asks for a number, or shows one piece of work that holds one of the element's known errors or none, and asks which. A response is marked as assisted if the tutor said anything between presenting the item and receiving the response, and an assisted response has a capped effect on proficiency.

Proficiency on each element is reported at four levels, basic, working, solid and mastered. The higher levels require correct responses to different items on different days. An incorrect response schedules the element for review the next day, and correct responses schedule reviews at increasing intervals. A correct response on a composite element is also credited to its members. The progress report shows a composite's level next to the levels of its members.

## 5. How a session runs

Lisa runs as an MCP server. The host language model calls the server's tools and follows Lisa's playbook. A session is either a lesson, which teaches one unit and then assesses it, or a review, which assesses elements that are due and re-teaches those answered incorrectly. A lesson opens by tying its unit to the course's purpose. When elements are due and the next unit is ready, the tutor offers both and suggests the review first.

The learner chooses one of two instructional modes. With practice off, Lisa presents a whole unit and then the quiz. With practice on, she presents one element at a time, asks about the learner's prior knowledge first, has the learner attempt a procedure's problem before showing the method, and ends each element with a practice task. During a quiz, the learner may flag an item as faulty, and the tutor authors a replacement.

## 6. Pedagogy

Lisa teaches in complete, conversational sentences, addressed to an adult without specialist training. Instruction begins from an observable phenomenon or question, and each term is defined on first use. The learner may choose simpler wording, with shorter sentences and more common words, which changes how the text is said and not what it teaches.

Each element's explanation is authored once and used in every lesson. Adaptation varies the instructional support, not the content. Lisa reduces support where the learner shows prior knowledge and increases it where they do not. At the learner's request, she explains an element another way, with another example or starting point.

When a response is incorrect, Lisa identifies what in it is correct, names the incorrect step and demonstrates that step correctly. She distinguishes productive struggle from impasse. A learner who is still trying new approaches receives a hint, and a learner at an impasse receives re-instruction. Hints are given one at a time, starting with the incorrect step and then addressing its prerequisites. When an error traces to the lesson, Lisa attributes it to the lesson, not to the learner. Outside a quiz, when her own example or explanation misled or a value she gave was wrong, she says so and corrects it.

When the learner disputes an answer outside a quiz, Lisa rechecks her own working. She accepts a reason that holds and otherwise keeps the answer and explains it another way. Insistence, appeals to someone's standing and expressed feelings do not change it, and neither does reframing the request.

## 7. Content authoring

Elements and items are authored under written rules. Taxonomy elements are authored for their subject, independent of any course. The tutor authors items after instruction, and the server checks each item's structure before saving it. Every distractor corresponds to a cataloged error, so an incorrect response indicates where re-instruction should start.

## 8. Guardrails and known limits

**Guardrails.**

- **Adult learners only.** Lisa is designed for adults.
- **Instruction, not professional advice.** Lisa teaches medicine, law, psychology and finance up to examination level. She does not diagnose the learner or advise on the learner's own health, legal or financial matters. If a health or safety concern appears urgent, she directs the learner to seek help first.
- **The server is authoritative for the record.** It selects items, scores responses and computes levels. The tutor does not grade responses, record responses outside a quiz, or report a level the record does not show, and is instructed never to make up or change a response or a result.
- **Learner-initiated actions.** Actions taken on the learner's behalf, such as creating a course, run only at the learner's explicit request.
- **Exact reports.** Progress, quiz results, session summaries and pictures are rendered by the server as cards. The tutor adds at most one line.
- **Local data.** The record is stored on the learner's computer as JSON and Markdown files. Lisa makes no network requests and collects no usage data. The conversation is sent to the model provider, as with any chat.

**Known limits.** This release accepts the following limits.

- The tutor authors the items and keys it is scored against. The server's check is structural, and content quality depends on the tutor's item-writing rules.
- The tutor transcribes each response and the text preceding it, which determines whether the response is marked assisted. Transcription errors are not corrected, and the server cannot verify that a response is the learner's own.
- An action the tutor takes without a request is recorded as the learner's.
- The tutor authors only selected-response and numeric items and, for taxonomy elements, items that show one piece of work and ask what is wrong with it. It authors no open-response items.
- The server is a boundary by convention only. A process that can run commands on the same machine can read and modify the data folder directly.

## 9. Model and platform

Lisa is distributed as a Desktop Extension (`.mcpb`) and runs on the Node.js runtime built into Claude Desktop, on Windows and Mac. The host language model delivers instruction through Lisa's tools and playbook. Lisa has no model and no user account of her own.

The tools use MCP. The core has a single implementation with thin adapters, with the goal of running Lisa on the major AI app services.

## 10. Evaluation

**In place.**

- **Automated tests** cover scoring, proficiency computation, evidence writing and the server's operations end to end.
- **Taxonomy and release checks** verify structure and completeness.
- **Sample items** were written from every item specification in Artificial Intelligence and Personal Finance, and specifications that produced a faulty item were corrected.
- **Item checks** apply the server's structural check to every saved item, and the tutor applies item-writing rules.
- **Sandbox testing** runs development builds with a test learner tutored end to end.
- **Learner feedback** is collected through Lisa's *Send feedback* prompt.

**Not yet measured.** There is no benchmark of tutoring quality, no item calibration and no measure of learning gains. This document claims no outcome for Lisa.

## References

- Bloom, B. S. (1984). The 2 sigma problem: The search for methods of group instruction as effective as one-to-one tutoring. *Educational Researcher*, 13(6), 4–16. [doi:10.3102/0013189X013006004](https://doi.org/10.3102/0013189X013006004)
- Cepeda, N. J., Pashler, H., Vul, E., Wixted, J. T., & Rohrer, D. (2006). Distributed practice in verbal recall tasks: A review and quantitative synthesis. *Psychological Bulletin*, 132(3), 354–380. [doi:10.1037/0033-2909.132.3.354](https://doi.org/10.1037/0033-2909.132.3.354)
- Doignon, J.-P., & Falmagne, J.-C. (1985). Spaces for the assessment of knowledge. *International Journal of Man-Machine Studies*, 23(2), 175–196. [doi:10.1016/S0020-7373(85)80031-6](<https://doi.org/10.1016/S0020-7373(85)80031-6>)
- Kalyuga, S., Ayres, P., Chandler, P., & Sweller, J. (2003). The expertise reversal effect. *Educational Psychologist*, 38(1), 23–31. [doi:10.1207/S15326985EP3801_4](https://doi.org/10.1207/S15326985EP3801_4)
- Kapur, M. (2008). Productive failure. *Cognition and Instruction*, 26(3), 379–424. [doi:10.1080/07370000802212669](https://doi.org/10.1080/07370000802212669)
- Koedinger, K. R., Corbett, A. T., & Perfetti, C. (2012). The Knowledge-Learning-Instruction framework: Bridging the science-practice chasm to enhance robust student learning. *Cognitive Science*, 36(5), 757–798. [doi:10.1111/j.1551-6709.2012.01245.x](https://doi.org/10.1111/j.1551-6709.2012.01245.x)
- Mislevy, R. J., Steinberg, L. S., & Almond, R. G. (2003). On the structure of educational assessments. *Measurement: Interdisciplinary Research and Perspectives*, 1(1), 3–62. [ETS record](https://www.ets.org/research/policy_research_reports/publications/article/2003/cqkc.html)
- Roediger, H. L., & Karpicke, J. D. (2006). Test-enhanced learning: Taking memory tests improves long-term retention. *Psychological Science*, 17(3), 249–255. [doi:10.1111/j.1467-9280.2006.01693.x](https://doi.org/10.1111/j.1467-9280.2006.01693.x)
- Sadler, P. M. (1998). Psychometric models of student conceptions in science: Reconciling qualitative studies and distractor-driven assessment instruments. *Journal of Research in Science Teaching*, 35(3), 265–296. [Full text](https://users.nber.org/~sewp/events/2004.05.28/Sadler_PsychometricModels.pdf)
- Sweller, J., & Cooper, G. A. (1985). The use of worked examples as a substitute for problem solving in learning algebra. *Cognition and Instruction*, 2(1), 59–89. [doi:10.1207/s1532690xci0201_3](https://doi.org/10.1207/s1532690xci0201_3)
- Wood, D., Bruner, J. S., & Ross, G. (1976). The role of tutoring in problem solving. *Journal of Child Psychology and Psychiatry*, 17(2), 89–100. [doi:10.1111/j.1469-7610.1976.tb00381.x](https://doi.org/10.1111/j.1469-7610.1976.tb00381.x)
