# Request Documentation Schema

This document defines the standardized structure used to document **individual API requests** inside the RBAC system. The goal is to maintain consistent documentation patterns for endpoints while keeping the content both human-readable and machine-processable for future indexing and retrieval workflows.

> The schema below should be followed as consistently as possible unless a request requires exceptional handling.

| Index | Section | Description |
|-------|---------|-------------|
| 1 | Name | Use a `#` heading representing the request name followed by a paragraph stating the request type. |
| 2 | Description | Use a `##` heading followed by a paragraph describing the purpose and operational behavior of the request. |
| 3 | Path | Use a `##` heading followed by a paragraph containing the request path and method. |
| 4 | Headers | Use a `##` heading followed by a table describing expected headers. If the request does not require additional headers, write: `This request does not expect additional defined headers.` |
| 5 | Query Parameters | Use a `##` heading followed by a table describing accepted query parameters. If there are none, write: `This request does not expect query parameters.` |
| 6 | Body | Use a `##` heading followed by a table describing the expected request body. If there is no body, write: `This request does not expect a body.` |
| 7 | Response | Use a `##` heading followed by a paragraph describing the response behavior and a JSON code snippet representing the expected response structure. |
| 8 | Errors to Expect | Use a `##` heading followed by a table describing possible errors, conditions, and expected messages or behavior. |
| 9 | Notes | Use one or multiple paragraphs for implementation notes, operational details, or important clarifications whenever needed. |