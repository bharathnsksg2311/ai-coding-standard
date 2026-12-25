# Detailed meeting notes – Small language models and AI monitoring

## Meeting objectives

The discussion covered two independent assignments.

1. **Small language models (SLMs).** Prepare a research-backed investment proposal for senior management. Explain where a specialized model could improve business outcomes, what it would cost to operate and how to test the opportunity.
2. **AI monitoring.** Compare two control inventories, identify gaps and duplication, assign controls to the appropriate architectural layers and test the framework against real applications.

Both assignments call for independent judgment. Challenge assumptions, explain recommendations and show how they would work in practice.

**Status.** These notes record the discussion and include suggested structures for the deliverables. The example controls, risk tiers, simulations and pilot roadmap are working proposals. The meeting did not establish a budget, an implementation commitment or a firm deadline.

## Contents

- [Part 1. SLM investment proposal](#part-1-slm-investment-proposal)
- [Part 2. AI monitoring and governance](#part-2-ai-monitoring-and-governance)
- [Part 3. Deliverables and action items](#part-3-deliverables-and-action-items)
- [Part 4. Overall expectations](#part-4-overall-expectations)

# Part 1. SLM investment proposal

## 1.1 Primary objective

> Why should a financial institution invest in small language models when it already has access to powerful large language models?

Build a presentation that senior management can use to make an investment decision. Explain the technology in plain English, show how other institutions use it, identify opportunities and describe the potential return on time, money and staff effort.

The story should move from a business problem to a testable proposal. Leadership should understand which tasks are worth investigating, where existing solutions remain suitable and what evidence would justify further investment.

## 1.2 Introduction to small language models

Start with the fundamentals.

- What is an SLM and how does it work?
- What makes a language model small? Explain model parameters and their relationship to memory and computation.
- What is the difference between a general-purpose model and a domain-specific model?
- How can an enterprise customize a model?
- Why are organizations exploring smaller models? What advantages and limitations should they expect?

Use one familiar task, such as summarizing a risk event, to illustrate the difference between broad language capability and expertise in a repeatable business process.

## 1.3 SLM and LLM comparison

| Comparison | Small language model | Large language model |
|---|---|---|
| Model size | Fewer parameters relative to the comparison model | More parameters |
| Primary suitability | Focused, repeatable tasks | Broad, varied or complex tasks |
| Computational requirements | Generally lower for comparable workloads | Generally higher |
| Infrastructure | May fit smaller environments | May require more capacity |
| Training cost | Potentially lower | Potentially higher |
| Fine-tuning cost | Generally lower for comparable methods | Generally higher for comparable methods |
| Inference cost | May be lower at sufficient volume | Depends on provider, utilization and workload |
| Response time | Potentially faster | Depends on deployment and workload |
| Memory consumption | Generally lower at the same precision | Generally higher at the same precision |
| Specialization | Can be optimized for selected tasks | Can also be specialized |
| General reasoning | Often more limited | Generally stronger |
| Deployment flexibility | May suit constrained environments | May require larger infrastructure |
| Customization | Depends on access to weights and licence | Depends on model and provider |
| Data control | Can support private deployment | Depends on deployment architecture |
| Maintenance | Potentially simpler for a focused task | Depends on the operating model |

Explain where a smaller model creates additional value and where the larger model should remain in use. Compare both on the same workload and quality requirements.

## 1.4 Why financial institutions should consider SLMs

The strongest starting point discussed was specialization using authorized proprietary data. A financial institution may have banking and risk data, internal policies, standard operating procedures, regulatory documents, financial reports, historical events, business terminology, compliance records, knowledge repositories, prior decisions and organization-specific workflows.

A general-purpose model may lack context about these processes. A specialized model could learn task conventions, follow reporting formats and classify information using the organization’s terminology.

Potential benefits include better task accuracy, more consistent responses, fewer irrelevant details, greater deployment flexibility, lower operating costs, reduced dependency on external providers and closer alignment with internal governance requirements.

## 1.5 Limitations of closed-source models

Some providers restrict access to model weights, architecture, training information, fine-tuning methods, deployment environments and model updates. These restrictions can make independent customization and behavioural analysis difficult. Recurring API costs and restrictions on sensitive data processing may also affect suitability.

An open-weight SLM may provide more control over deployment and customization. Evaluate model size, access to weights, licence terms, available training methods and hosting options separately. Both small and large models can be proprietary or open-weight. Access to weights alone does not explain every model decision.

## 1.6 Fine-tuning with proprietary data

Consider a model that supports risk policies, procedures and historical examples. Establish authorization for the proposed use of each dataset before preparing training or evaluation records.

```mermaid
flowchart TD
    A[Approved enterprise data] --> B[Collect and prepare examples]
    B --> C[Clean and validate data]
    C --> D[Select a base SLM]
    D --> E[Adapt to the domain]
    E --> F[Fine-tune for the task]
    F --> G[Evaluate and benchmark]
    G --> H[Review controls]
    H --> I[Specialized model]
    I --> J[Business applications]
```

| Method | Purpose |
|---|---|
| Continual pretraining | Improve familiarity with domain language and patterns |
| Supervised fine-tuning | Teach specific tasks and instruction following |
| LoRA | Train a smaller set of adapter parameters |
| QLoRA | Reduce memory requirements during adapter training |
| Knowledge distillation | Transfer selected capabilities from a larger model |
| Retrieval-augmented generation (RAG) | Retrieve relevant enterprise information at request time |
| Preference optimization | Align responses with preferred behaviour |
| Evaluation | Measure correctness, reliability and suitability |

**Policy example.** Specialized examples could teach internal terminology, response formats, classification rules and reporting conventions. Retrieval can supply the current approved policy text. Test whether combining these methods improves responses over prompting or retrieval alone. Keep evaluation examples separate from training data.

## 1.7 SLMs, LLMs and agentic AI

| Concept | Meaning |
|---|---|
| SLM | A smaller language model that can support focused tasks |
| LLM | A larger language model capable of handling a broad range of tasks |
| AI agent | A system using a model, instructions and tools to perform tasks |
| Agentic AI | An architecture for planning and executing activities |
| Multi-agent system | Multiple agents collaborating on a workflow |
| Model Context Protocol (MCP) | A standard for connecting AI systems to tools and data sources |
| RAG | Retrieval of relevant information before generating an answer |
| Fine-tuning | Additional training to adapt model behaviour |

Either an SLM or an LLM can power an agent. Explain the choice of model separately from the decision to introduce agents and tools.

## 1.8 Specialized agents powered by SLMs

The discussion explored an example involving ten specialized agents. Each might use an individually adapted model or share a model with other agents. The number of agents was illustrative.

```mermaid
flowchart TD
    A[Business request] --> B[Route work]
    B --> C[Policy agent]
    B --> D[SQL agent]
    B --> E[Risk analysis agent]
    B --> F[Summarization agent]
    C --> G[Combine results]
    D --> G
    E --> G
    F --> G
    G --> H[Validate response]
    H --> I[Business output]
```

| Agent | Responsibility |
|---|---|
| Policy | Answer internal policy questions |
| SQL | Generate database queries |
| Summarization | Condense lengthy documents |
| Risk analysis | Identify risk-related information |
| Classification | Categorize business records |
| Extraction | Convert unstructured information into fields |
| Compliance | Identify relevant compliance requirements |
| Validation | Check generated information |
| Reporting | Generate standardized reports |
| Knowledge | Retrieve relevant enterprise information |

Explain how agents collaborate, how models can be reused, how orchestration manages permissions and how complex exceptions reach a larger model or human reviewer. Assess the full workflow, including the cost and latency of coordination, retries and validation. The hypothesis that specialized agents could outperform a general-purpose agent on selected tasks requires benchmarking.

## 1.9 Industry research and market trends

Gartner was specifically recommended for industry research. Examine enterprise adoption, specialization, cost optimization, private and on-premises deployment, data sovereignty, model ownership, financial sector investment, infrastructure needs and the role of smaller models in agentic systems. Include predictions, practical challenges, early adopter results and open-weight model adoption.

Potential sources include Gartner, McKinsey, Deloitte, Accenture, NVIDIA, Microsoft Research, Google Research, IBM Research, Hugging Face, academic papers, institutional publications, engineering blogs, conference presentations and industry white papers.

Identify publication dates, distinguish forecasts from observed outcomes and link significant claims to original evidence.

## 1.10 Financial industry case studies

Coinbase was specifically mentioned. The speaker recalled a publication from approximately two or three months before the meeting. Locate the original publication and verify the model, implementation and reported outcomes before citing it.

| Research candidate | Area to investigate |
|---|---|
| HSBC | Specialized models for investment intelligence |
| JPMorgan Chase | Domain-specific financial AI |
| Morgan Stanley | Research and knowledge assistants |
| Barclays | Enterprise financial AI applications |
| Goldman Sachs | Specialized financial workflows |
| Bloomberg | Financial domain language models |
| Bank for International Settlements | Central banking language models |
| YES BANK | Banking AI applications |
| Coinbase | Small models and specialized AI workflows |

These are research leads. Verify whether each example actually involved an SLM. Label broader financial AI examples separately.

### Questions for each case study

1. What business problem did the institution face?
2. What limited the previous approach?
3. Why did the institution consider specialization?
4. Which base model did it select?
5. How large was the model?
6. What kind of dataset did it use?
7. How much training data did it have?
8. Which training or fine-tuning method did it use?
9. What was the input?
10. What was the expected output?
11. How was the model evaluated?
12. What was the comparison baseline?
13. Which improvements were measured?
14. What business benefits were reported?
15. Was the work a research experiment, a pilot or a production deployment?
16. Which limitations were reported?
17. What could another financial institution learn?
18. Where is the original reference?

## 1.11 High-level enterprise use cases

Broad categories are sufficient at this stage. A separate use case for every Risk Management department is unnecessary.

| Use case | Business application |
|---|---|
| SQL generation | Convert natural language into database queries |
| Document summarization | Condense financial documents |
| Risk event summarization | Preserve key event facts in a brief report |
| Financial sentiment analysis | Identify sentiment in market information |
| Information extraction | Extract important fields from documents |
| Document classification | Categorize business documents |
| Policy questions | Answer questions using approved policies |
| Report generation | Produce standardized reports |
| Regulatory analysis | Identify potentially relevant requirements |
| Knowledge management | Help employees find internal information |
| Data validation | Flag inconsistent information |
| Email classification | Categorize and route communications |
| Ticket classification | Route service management requests |
| Code generation | Generate task-specific code for review |
| Financial entity recognition | Identify entities and domain terminology |
| Contract analysis | Locate relevant contractual language |
| Business communication | Draft standardized communications |
| Knowledge article generation | Turn historical resolutions into reusable guidance |
| Risk classification | Categorize risk information |
| Structured output | Convert free text into defined fields |

## 1.12 Business benefits and return on investment

A qualitative business case is sufficient for this stage. Exact financial projections were not requested.

| Investment area | Potential return | What to examine during a pilot |
|---|---|---|
| Training and fine-tuning | Lower adaptation costs and fewer task errors | Compute, staff time and errors on unseen cases |
| Infrastructure | Lower memory and processing requirements | Capacity, utilization and hosting cost |
| Inference | More economical high-volume processing | Cost per accepted result, including retries |
| Proprietary data preparation | Better terminology and format adherence | Reviewer corrections and missing facts |
| Workflow automation | Reduced manual effort and turnaround time | End-to-end processing and review time |
| Evaluation and monitoring | Fewer consequential errors | Severity and frequency of failures |
| Private deployment | Greater control over sensitive information | Data flows, access controls and operating effort |
| Internal expertise | Reduced reliance on external providers | Maintenance, upgrades and support needs |
| Reusable models | Less repeated development across applications | Effort to onboard a second task |

Include ongoing maintenance, governance, evaluation and infrastructure costs. A lower price per model call may still leave the organization with higher total costs if a workflow needs many calls or extensive human correction.

## 1.13 Proposed implementation roadmap

| Phase | Activity | Expected outcome |
|---|---|---|
| 1 | Research the industry | Evidence of relevant opportunities |
| 2 | Identify business needs | Shortlist of use cases |
| 3 | Select models | Suitable candidates and alternatives |
| 4 | Identify authorized data | Approved training and evaluation material |
| 5 | Evaluate current approach | Baseline performance |
| 6 | Adapt and experiment | Candidate specialized model |
| 7 | Benchmark | Comparison of accuracy, latency and total cost |
| 8 | Validate controls | Governance and risk assessment |
| 9 | Run a controlled pilot | Practical business evidence |
| 10 | Assess value | Recommendation to continue, revise or stop |
| 11 | Consider wider adoption | Reusable capability if results justify it |

**Suggested decision for management.** Authorize a limited evaluation of one repeatable task. Agree on success criteria before testing. Compare the current workflow, a general-purpose model and an SLM using the same representative cases. Expand only if the evidence supports a business advantage while meeting quality and control requirements.

## 1.14 Suggested executive presentation

| Slide | Topic |
|---:|---|
| 1 | The business case for small language models |
| 2 | Executive summary and decision requested |
| 3 | Current enterprise AI landscape |
| 4 | Challenges with general-purpose models |
| 5 | Introduction to SLMs |
| 6 | SLM and LLM comparison |
| 7 | Why specialization matters |
| 8 | Using proprietary enterprise data |
| 9 | Fine-tuning and domain adaptation |
| 10 | Choosing between prompting, retrieval and fine-tuning |
| 11 | SLMs and agentic AI |
| 12 | Specialized multi-agent architecture |
| 13 | Industry trends and Gartner research |
| 14 | Financial industry adoption |
| 15 | Verified financial institution case studies |
| 16 | Potential enterprise use cases |
| 17 | Risk Management opportunities |
| 18 | Business benefits |
| 19 | Qualitative return on investment |
| 20 | Risks, limitations and governance |
| 21 | Proposed pilot and benchmarking |
| 22 | Implementation roadmap |
| 23 | Investment recommendation and next steps |
| 24 | References and supporting research |

## 1.15 Professional development opportunity

If management approves the initiative, the internal AI team could receive responsibility for training, fine-tuning and experimentation. This would offer experience in an end-to-end AI project, domain adaptation, evaluation and benchmarking.

The speaker also encouraged the presenter to develop business proposal and executive communication skills, take ownership of a strategic initiative and potentially present directly to senior management. Participation was described as an opportunity. The speaker acknowledged the breadth of the research and allowed time for thorough investigation.

# Part 2. AI monitoring and governance

## 2.1 Primary objective

The existing framework draws on external research, internal requirements and expectations from different control functions. A second list of monitoring controls was developed independently. Compare the two lists, identify uncovered risks, remove duplication and test whether the framework works in real applications.

For each control, explain what risk it addresses, where it operates, who owns it, who can inherit it, when it applies, how it is measured, how often it is reviewed and what evidence demonstrates effectiveness.

## 2.2 Five architectural layers

```mermaid
flowchart BT
    A[Infrastructure] --> B[Model]
    B --> C[Orchestration]
    C --> D[Application]
    D --> E[Use case]
```

### Infrastructure

The common technical environment includes cloud infrastructure, private VPCs, networks, compute, data storage, encryption, key management, secrets and approved endpoint connectivity. Potential controls include private access, encryption in transit and at rest, managed keys, vaulted credentials, network restrictions, access logs and infrastructure monitoring.

### Model

This layer covers LLMs, SLMs, traditional machine learning, embeddings and fine-tuned models. Maintain an inventory of evaluated models and versions. Assess model approval, safety, red teaming, performance, limitations, training data, changes and model risk before release to developers.

### Orchestration

This layer coordinates agents, models, tools, MCP servers, workflows, model routing and agent communication. Reusable controls include agent identity, authentication, authorization, approved tools, permission checks, tool invocation logs, workflow validation, execution limits and human approval mechanisms.

### Application

Identify the application through which users access AI or the system to which AI connects. The discussion used BaaS accessed through an API, Iris and Claude Code as examples. Consider SSO, roles, sessions, API access, user activity, audit logs, input and output validation and application-specific restrictions.

### Use case

Describe the actual business task, such as risk event summarization, policy questions, code generation, performance monitoring, financial predictions, SQL generation, document analysis or reporting. For a prediction, establish how the result will be compared with the actual outcome. For a summary, assess accuracy and omissions. Define business thresholds, human validation, failure impact and ongoing performance checks.

## 2.3 Review and comparison of controls

The presenter was still consolidating controls and was uncertain about overlap, gaps and correct placement. Review the appendix with detailed control definitions before deciding that similar names describe the same requirement.

| Inventory category | Meeting clarification |
|---|---|
| Baseline controls | 51 |
| Total controls | Approximately 66, to be confirmed |
| Difference | About 15 if the estimate is correct. Confirm the classification of each item. |

The figure of 51 refers only to the baseline. Verify the complete inventory against the source document. Compare the purpose, coverage and evidence for every control. Flag duplicated effort, impractical requirements, vague definitions, misplaced responsibilities, uncovered risks and controls already enforced by a shared layer.

| Control discussed | Independent inventory | Candidate recommendation | Reason |
|---|---|---|---|
| SSO | Compare | Retain at application layer | Common sign-in for supported paths |
| Agent identity | Compare | Centralize in orchestration | Reusable identity mechanism |
| Model red teaming | Compare | Centralize at model release | Avoid repeating model-wide testing |
| Knowledge freshness | Compare | Apply conditionally | Requires a knowledge source |
| Additional risk | Verify both inventories | Add if coverage is missing | Document the gap and expected evidence |

Use retain, add, remove, merge, modify, reclassify, move, make conditional or make inheritable as appropriate. Explain every recommendation. When removing a duplicate, identify the surviving control and the evidence that covers the original risk.

## 2.4 Control inheritance and optimization

> Implement shared controls at the lowest layer that can enforce them reliably. Let applications inherit the protection and document the business-specific checks that remain.

This can reduce repeated development, cost and maintenance while improving consistency, auditability and monitoring. Confirm that every relevant path actually uses the shared service.

### Example 1. Single sign-on

An application supporting five use cases can implement SSO once. All five can reuse the authenticated session when their access paths enforce it. Check APIs and non-interactive jobs separately.

```mermaid
flowchart TD
    A[Application SSO] --> B[Use case 1]
    A --> C[Use case 2]
    A --> D[Use case 3]
    A --> E[Use case 4]
    A --> F[Use case 5]
```

### Example 2. Private VPC access

Infrastructure teams can enforce approved private connectivity. Use case teams demonstrate that their workloads, integrations and data flows run within the controlled environment.

### Example 3. Data encryption

Establish common encryption in transit and at rest using managed keys. Verify coverage for each storage location and data transfer. Check any storage or export outside the shared environment separately.

### Example 4. Vaulted access

Provide an approved shared mechanism for credentials, passwords, secrets and API keys. Applications integrate with it and retain evidence that credentials are handled through the approved mechanism.

### Example 5. Agent identity

Provide a common way to assign and track agent identities through orchestration. Each agent still requires permissions appropriate to its business task.

```mermaid
flowchart TD
    A[Agent identity management] --> B[Orchestration framework]
    B --> C[Risk agent]
    B --> D[Policy agent]
    B --> E[SQL agent]
    B --> F[Reporting agent]
```

### Example 6. Model red teaming

The speaker used Opus 5.5 through Claude Code as an illustration. Confirm the actual model and approved version against the internal inventory.

The proposed central model or infrastructure team would evaluate the model, perform model-level red teaming, record vulnerabilities and limits, validate enterprise requirements, approve the version, publish it in the inventory, make it available and retain the evaluation evidence.

Developers can reuse that evidence for the covered version and scope. Application teams still evaluate their prompts, connected data, agents, MCP integrations, external tools, permissions and business workflows.

### Example 7. Approved model endpoints

The model team maintains the approved model inventory. Infrastructure restricts network access to permitted endpoints. Review both the approval record and connectivity evidence so that a permitted endpoint does not become the sole evidence for the model version in use.

## 2.5 Proposed control placement

| Control | Primary layer | Who can inherit it or what remains local |
|---|---|---|
| Private VPC access | Infrastructure | Workloads within the approved boundary |
| Encryption at rest | Infrastructure | Covered storage locations |
| Encryption in transit | Infrastructure | Covered connections |
| Managed keys | Infrastructure | Services using the key management facility |
| Vaulted credentials | Infrastructure | Integrated applications |
| Approved endpoints | Infrastructure | Workloads using restricted routes |
| Network restrictions | Infrastructure | Covered network paths |
| Model red teaming | Model | Consumers of the evaluated version |
| Model approval | Model | Approved consumers within scope |
| Model inventory | Model | Registered model consumers |
| Model version management | Model | Consumers with traceable versions |
| Agent identity | Orchestration | Agent-based use cases |
| MCP access | Orchestration | Workflows using MCP |
| Tool invocation controls | Orchestration | Tool-enabled workflows |
| Agent execution monitoring | Orchestration | Agent-based workflows |
| SSO | Application | Interactive use cases |
| Role-based access | Application | Users covered by application roles |
| Session management | Application | Interactive sessions |
| Prediction accuracy | Use case | Business-specific outcome test |
| Summary correctness | Use case | Source-to-summary comparison |
| Business output validation | Use case | Domain-specific acceptance criteria |
| Human approval | Application or use case | Common mechanism, local approval rules |

For each mapping explain why the layer can enforce the control. Record its owner, scope, evidence, exceptions and any remaining local work.

## 2.6 Baseline and conditional controls

Baseline requirements apply across the defined environment, directly or through inheritance. Potential examples include approved infrastructure, secure connectivity, encryption, approved model access, identity management, audit logs, data protection, inventory, incident management, monitoring, change management and control ownership. Validate the actual baseline against internal requirements.

A conditional control becomes mandatory when its trigger is present. Applicability and inheritance are separate decisions. An agent identity requirement can be conditional and centrally inherited at the same time.

| Control | Trigger |
|---|---|
| Knowledge freshness | Uses a knowledge base |
| Retrieval accuracy | Retrieves documents for an answer |
| Training data bias | Trains or fine-tunes a model |
| Training data quality | Uses training data |
| Agent identity | Uses an AI agent |
| MCP access | Connects to MCP servers |
| Tool execution monitoring | Invokes external tools |
| Licensed data validation | Processes licensed information |
| Prediction accuracy | Generates predictions |
| Drift monitoring | Has relevant measurable performance or distribution changes |
| Human approval | Performs consequential actions requiring review |
| SQL validation | Generates or executes SQL |
| Code security validation | Generates executable code |
| Citation validation | Produces source-based answers |
| Summary completeness | Generates summaries |

**Knowledge freshness.** Check the last refresh, availability of current documents, retirement of superseded policies, version handling and whether responses reflect changes. Mark the control inapplicable when there is no relevant knowledge base.

**Training data bias.** Assess representation, imbalance, historical bias, missing records, inconsistent classifications and expected outputs when training or fine-tuning. A prompt-only developer may inherit relevant provider assessment evidence or have no direct training-data responsibility. Assess output bias separately where it could affect the business outcome.

**Licensed market data.** The speaker highlighted that paid access alone may not establish permission for AI use. Review the relevant agreement for AI processing, model training, fine-tuning, external processing, redistribution, storage of derived information and third-party sharing. Obtain evidence such as a clause reference, authorized processing conditions, data owner confirmation or legal and compliance review where required. Resolve unclear permissions before using the data. Identify similar triggers across the remaining inventory.

## 2.7 Control thresholds

For every measurable control, define the metric, acceptable range, warning level, breach condition, action, notification recipient, escalation path, evidence and remediation tracking.

| Control | Measure | Threshold approach |
|---|---|---|
| Prediction accuracy | Correct predictions | Approved performance baseline |
| Knowledge freshness | Age of information | Approved refresh period |
| Hallucination | Unsupported responses | Business tolerance |
| Unauthorized access | Unauthorized activity | Block and investigate |
| Model drift | Distribution change | Validated drift tolerance |
| Response latency | Response time | Application service level |
| Agent execution | Unauthorized tool calls | Block and investigate |
| Licensed data | Valid usage evidence | Verify before processing |
| Summary completeness | Missing critical information | Business-approved tolerance |
| Retrieval quality | Relevant retrieved information | Approved evaluation baseline |

No numerical thresholds were finalized. Set them using business exposure, model capability and internal requirements.

## 2.8 Risk-based monitoring

The speaker described three assessment dimensions.

1. **Purpose.** Determine whether the system provides information, supports decisions, changes processes, recommends financial actions, acts autonomously or influences regulatory activities and risk policies.
2. **Exposure and impact.** Consider financial loss, regulatory breaches, disruption, policy errors, effects on important decisions, user population, reversibility, operational harm and reputational damage.
3. **Complexity.** Consider structured and unstructured inputs, interpretability, uncertainty, generated outputs, tool access and autonomy. Traditional machine learning was discussed as potentially medium complexity and LLMs as potentially harder to interpret. Assess the actual system and consequences before assigning a tier.

```mermaid
flowchart TD
    A[Purpose] --> D[Risk assessment]
    B[Exposure and impact] --> D
    C[Complexity] --> D
    D --> E[Risk tier]
    E --> F[Applicable controls]
    E --> G[Monitoring frequency]
    E --> H[Reporting requirements]
```

## 2.9 Forum and GDS example

In the Forum example, an inaccurate answer still needs correction, but the speaker expected limited impact on business activity. GDS was described as a widely used source of Risk Management policies and procedures. A wrong answer could affect how employees interpret policies, change procedures or make risk decisions.

| Factor | Forum example | GDS example |
|---|---|---|
| Purpose | General information | Risk policies and procedures |
| Business dependency | Relatively limited | Higher |
| Effect of an error | Incorrect information | Potential changes to business activity |
| Regulatory exposure | Potentially limited | Potentially significant |
| Correction | Relatively straightforward | May require wider remediation |
| Review | Potentially less frequent | Potentially more frequent |

Two applications using the same model can warrant different risk tiers. Confirm their actual use and business impact before assigning a rating.

## 2.10 Monitoring and reporting frequency

The meeting identified four reporting intervals. The following tier mapping is illustrative and requires confirmation.

| Tier | Risk | Formal review and reporting |
|---|---|---|
| 1 | Very high | Monthly |
| 2 | High | Quarterly |
| 3 | Medium | Semi-annually |
| 4 | Low | Annually |

Distinguish continuous checks for live failures, event-based responses, periodic control testing, management reporting, reassessment after material changes and independent validation where appropriate. An annual reporting cycle can coexist with immediate alerts for unauthorized access.

## 2.11 Practical validation using existing applications

Review the internal Risk AI page and the control-definition appendix. Confirm exact application names, architecture and actual use cases. The scenarios below are proposed tests. They do not establish deployed functionality or passed controls.

For each application, answer these questions.

1. What does the application do?
2. What business purpose does it serve?
3. Which model and version does it use?
4. What data does it process?
5. Does it use agents?
6. Does it use MCP?
7. Does it use a knowledge base?
8. Does it process licensed data?
9. Does it invoke external tools?
10. Does it perform automated actions?
11. What happens if an output is wrong?
12. Which controls apply?
13. Which controls are inherited?
14. Which controls require local implementation?
15. Which controls are inapplicable and why?
16. Which controls are missing?
17. Which risk tier is appropriate?
18. How often should it be monitored and reviewed?
19. What logs should it generate?
20. What evidence demonstrates effectiveness?

## 2.12 Simulation 1 – Claude Code

Follow a coding request from sign-in through repository access, model invocation, suggested changes and human review. Check sensitive information handling, data leakage prevention, application restrictions, unauthorized command prevention and audit evidence.

| Layer | Example checks |
|---|---|
| Infrastructure | Connectivity, encryption and endpoint restrictions |
| Model | Approval and model-level red teaming |
| Orchestration | Agent identity, tool permissions and MCP restrictions |
| Application | SSO, repository access and user permissions |
| Use case | Code correctness, security validation and human review |

Identify which checks are inherited and which depend on the particular repository or development workflow.

## 2.13 Simulation 2 – Navin Performance Monitoring

Confirm whether the system predicts outcomes or monitors existing performance. Check data completeness and quality, processing failures, version tracking, thresholds, alerts and historical comparisons. If predictive, compare predictions against actual outcomes and evaluate accuracy, false positives, false negatives, drift and degradation. Establish who reviews missed alerts and whether the business outcome was correct.

## 2.14 Simulation 3 – NVG Agent

Trace a request through agent identity, authentication, authorization, tool permissions and MCP approvals. Check activity logs, action validation, unauthorized action prevention, execution limits, agent communication, data leakage controls, human approval, failure handling and traceability. Determine which protections orchestration provides and which decisions need business rules.

## 2.15 Simulation 4 – Risk Event Summarization

**Input.** A detailed report describing an event, financial impact, root cause, corrective actions and current status.

**Expected output.** A concise account that preserves material facts and uses the correct business terminology.

Compare the summary against the original. Verify amounts, dates, cause, actions and status. Look for omissions, unsupported statements, misinterpretations and inconsistent terminology. Review source traceability, sensitive data handling, input completeness, human validation and trends in output quality.

## 2.16 Cross-application applicability matrix

This example assumes shared infrastructure and approved services where indicated. Validate all inheritance claims and exclusions against the actual workflows.

| Control | Claude Code | Performance monitoring | NVG Agent | Risk summaries |
|---|---|---|---|---|
| Encryption | Inherited | Inherited | Inherited | Inherited |
| Approved model | Inherited | Inherited if used | Inherited | Inherited |
| Model red teaming | Inherited | If relevant | Inherited | Inherited |
| Agent identity | Conditional | Conditional | Required | Conditional |
| MCP controls | Conditional | Conditional | Conditional | Conditional |
| Prediction accuracy | N/A | If predictive | Conditional | N/A |
| Summary accuracy | Conditional | N/A | Conditional | Required |
| Knowledge freshness | Conditional | Conditional | Conditional | Conditional |
| Code validation | Required for generated code | N/A | Conditional | N/A |
| Training data bias | Conditional | Conditional | Conditional | Conditional |
| Licensed data | Conditional | Conditional | Conditional | Conditional |
| Human approval | Conditional | Conditional | Conditional | Conditional |
| Audit logging | Required | Required | Required | Required |

Look for controls that assume features the application lacks, risks without coverage, incorrect placement, impractical requirements and repeated implementation. Record how each scenario changes the proposed control set.

## 2.17 End-to-end logging and traceability

The presenter had begun simulating linked records across layers. Extend that work so an authorized reviewer can reconstruct one transaction, see each mandatory check and identify failures or missing evidence.

```mermaid
flowchart TD
    A[Request a risk summary] --> B[Authenticate user]
    B --> C[Start workflow]
    C --> D[Invoke approved model]
    D --> E[Process within approved infrastructure]
    E --> F[Generate summary]
    F --> G[Validate output]
    G --> H[Return result]
```

| Layer | Example evidence |
|---|---|
| Infrastructure | Network access, endpoint and encryption status |
| Model | Model ID, version and inference status |
| Orchestration | Agent ID, workflow ID and tool invocation |
| Application | User reference, session and authorization |
| Use case | Business purpose, validation and quality measures |

Connect records using a common trace ID. Determine who initiated the request, which application, agent, model and authorized sources were involved, which controls applied, which were inherited, which passed or failed, what thresholds were breached and what corrective action followed. Minimize unnecessary capture of sensitive information.

### Illustrative linked record

| Field | Example |
|---|---|
| Trace ID | TRACE-10001 |
| Application | Risk Event Summarization |
| Use case | Generate risk event summary |
| User reference | USER-001 |
| Agent reference | AGENT-001, if used |
| Model reference | MODEL-001 |
| Infrastructure control | Passed |
| Model approval | Inherited and verified |
| Access control | Passed |
| Output validation | Passed |
| Final status | Completed |

## 2.18 Proposed ownership

| Layer or function | Proposed owner | Responsibilities |
|---|---|---|
| Infrastructure | Cloud and infrastructure team | Network, encryption, connectivity and infrastructure security |
| Model | Central AI and model team | Approval, evaluation, red teaming and inventory |
| Orchestration | AI platform team | Agents, MCP, tool permissions and workflow monitoring |
| Application | Application development team | Authentication, authorization and application controls |
| Use case | Business and use case owners | Accuracy, thresholds and outcome validation |
| Governance | Risk and control functions | Oversight, assessment and control effectiveness |

Confirm the actual owners for implementation, monitoring and remediation.

## 2.19 Expected monitoring document structure

| Section | Content |
|---:|---|
| 1 | Executive summary |
| 2 | Monitoring objectives |
| 3 | Existing framework review |
| 4 | Comparison of both inventories |
| 5 | Control gap analysis |
| 6 | Duplicate and overlapping controls |
| 7 | Recommended additions |
| 8 | Removal or consolidation recommendations |
| 9 | Five-layer architecture |
| 10 | Control placement and justification |
| 11 | Inheritance framework |
| 12 | Baseline controls |
| 13 | Conditional controls and applicability rules |
| 14 | Metrics and thresholds |
| 15 | Risk assessment method |
| 16 | Risk tiers |
| 17 | Monitoring and reporting frequencies |
| 18 | Ownership and responsibilities |
| 19 | Claude Code simulation |
| 20 | Performance monitoring simulation |
| 21 | NVG Agent simulation |
| 22 | Risk event summarization simulation |
| 23 | End-to-end logs and traceability |
| 24 | Findings and recommendations |
| 25 | Detailed control definitions and appendix |

## 2.20 Recommended master control register

Maintain a spreadsheet with one row per control and the following fields.

| Field | Purpose |
|---|---|
| Control ID | Unique identifier |
| Control name | Short descriptive name |
| Definition | Exact requirement |
| Risk addressed | Failure or harm being mitigated |
| Objective | Expected outcome |
| Existing control | Reference in the original inventory |
| Proposed control | Reference in the independent inventory |
| Gap | Missing or incomplete coverage |
| Recommendation | Retain, add, remove, merge, move or modify |
| Existing layer | Current placement |
| Recommended layer | Proposed placement |
| Justification | Why this layer can enforce the requirement |
| Owner | Responsible team |
| Baseline or conditional | Applicability classification |
| Applicability condition | Trigger for the requirement |
| Inheritable | Whether others can reuse it |
| Inherited from | Providing service or control |
| Implementation method | How it operates |
| Monitoring metric | What is measured |
| Warning threshold | Early indication of deterioration |
| Breach threshold | Unacceptable outcome |
| Monitoring frequency | How often the check runs |
| Reporting frequency | How often results are formally reviewed |
| Evidence | Proof of implementation and operation |
| Breach action | Response and escalation |
| Application mapping | Relevant applications |
| Risk tier | Associated classification |
| Remarks | Exceptions, limits and open questions |

# Part 3. Deliverables and action items

## 3.1 SLM investment proposal

| No. | Action | Expected output |
|---:|---|---|
| 1 | Research SLMs | Findings and limitations |
| 2 | Review Gartner publications | Industry insights |
| 3 | Investigate the Coinbase publication | Verified case study if supported |
| 4 | Research financial institutions | Banking case studies |
| 5 | Compare SLMs and LLMs | Technical and business comparison |
| 6 | Explain proprietary data use | Domain specialization strategy |
| 7 | Explain fine-tuning methods | High-level technical approach |
| 8 | Explore specialized agents | Multi-agent architecture |
| 9 | Identify enterprise use cases | Opportunity list |
| 10 | Assess benefits | Qualitative ROI |
| 11 | Identify risks and limits | Balanced investment assessment |
| 12 | Propose a roadmap | Pilot strategy |
| 13 | Prepare an executive deck | Presentation for management |
| 14 | Provide credible references | Supporting research appendix |

## 3.2 AI monitoring framework

| No. | Action | Expected output |
|---:|---|---|
| 1 | Review the existing inventory | Confirmed scope and count |
| 2 | Read the definition appendix | Interpretation of requirements |
| 3 | Compare inventories | Comparison matrix |
| 4 | Identify missing controls | Gap analysis |
| 5 | Identify overlaps | Consolidation recommendations |
| 6 | Identify unnecessary controls | Justified removal recommendations |
| 7 | Review placement | Layer-by-layer mapping |
| 8 | Establish inheritance | Reusable framework |
| 9 | Define baseline controls | Mandatory inventory |
| 10 | Define conditional controls | Applicability rules |
| 11 | Establish thresholds | Metrics and escalation criteria |
| 12 | Develop risk assessment method | Risk classification model |
| 13 | Define review frequencies | Risk-based schedule |
| 14 | Review the internal Risk AI page | Verified application inventory |
| 15 | Simulate Claude Code | Coding assistant control assessment |
| 16 | Simulate performance monitoring | Monitoring and prediction assessment |
| 17 | Simulate NVG Agent | Agent control assessment |
| 18 | Simulate risk event summarization | Generative AI control assessment |
| 19 | Link monitoring records | End-to-end trace design |
| 20 | Confirm ownership | Responsibility matrix |
| 21 | Prepare control register | Detailed spreadsheet |
| 22 | Document recommendations | Comprehensive assessment |

# Part 4. Overall expectations

| Area | Small language models | AI monitoring |
|---|---|---|
| Objective | Support an investment decision | Establish practical governance |
| Main deliverable | Executive presentation | Assessment document and register |
| Research | Industry and financial institutions | Existing controls and internal requirements |
| Technical analysis | Specialization and fine-tuning | Architecture and control placement |
| Business analysis | Returns and operating costs | Risk and exposure |
| Practical validation | Pilot and benchmarks | Application simulations |
| Audience | Senior management | Governance, technology and control teams |
| Contribution | Explain the case for investment | Challenge and improve the framework |
| Outcome | Decision on a limited investment | Reusable risk-based monitoring |

## Expectations across both initiatives

1. **Independent thinking.** Challenge assumptions and explain alternatives with evidence.
2. **Architecture knowledge.** Understand how infrastructure, models, agents, MCP, applications and business tasks interact.
3. **Business understanding.** Explain the potential value, operating costs and risks of AI.
4. **Practical implementation.** Test theoretical recommendations against actual workflows.
5. **Research and evidence.** Use credible sources, practical observations and measurable evaluation methods.
6. **Executive communication.** Present complex technical findings in plain language with a clear decision for leadership.
7. **Ownership.** Evaluate the existing approach, develop recommendations and present independent findings.

## Final questions for the two deliverables

**SLM investment proposal.** Which tasks justify specialization, what evidence supports the opportunity, what return is plausible and what should management authorize first?

**AI monitoring framework.** Which controls address each risk, who enforces them, what can be inherited, when do conditional requirements apply and how will the team demonstrate effectiveness in real applications?

**Items to confirm.** Verify the control inventory and appendix, internal application names and workflows, model versions, ownership, thresholds, reporting tiers and research publications. The proposed simulations and example records illustrate the requested review. They do not document completed testing.
