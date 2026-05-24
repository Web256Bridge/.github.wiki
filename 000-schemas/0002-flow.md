# Flow Documentation Schema

This document defines the standardized structure used to document **operational flows and user journeys** inside the RBAC system. The goal is to maintain consistent documentation patterns for multi-step processes while keeping the content both human-readable and machine-processable for future indexing and retrieval workflows.

> The schema below should be followed as consistently as possible unless a flow requires exceptional handling.

| Index | Section | Description |
|-------|---------|-------------|
| 1 | Name | Use a `#` heading representing the flow name. |
| 2 | Description | Use a `##` heading followed by a paragraph describing the purpose, scope, and operational behavior of the flow. |
| 3 | Preconditions | Use a `##` heading followed by paragraphs or lists describing the required state before the flow can begin. If there are none, write: `This flow does not require explicit preconditions.` |
| 4 | Postconditions | Use a `##` heading followed by paragraphs or lists describing the resulting system state after the flow completes. If there are none, write: `This flow does not define explicit postconditions.` |
| 5 | Flow | Use a `##` heading followed by a table describing the ordered sequence of actions, actors, and resulting behavior throughout the flow. |
| 6 | Related Endpoints | Use a `##` heading followed by a list of relatively linked endpoints related to the flow. If there are none, write: `This flow does not currently reference related endpoints.` |
| 7 | Related Flows | Use a `##` heading followed by a list of relatively linked flows related to the current operational behavior. If there are none, write: `This flow does not currently reference related flows.` |
| 8 | Errors to Expect | Use a `##` heading followed by a table describing possible failure points, rejection conditions, and expected system behavior. |
| 9 | Notes | Use one or multiple paragraphs for implementation notes, operational clarifications, architectural considerations, or exceptional cases whenever needed. |