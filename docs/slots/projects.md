---
search:
  boost: 5.0
---

# Slot: projects 


_All Project records in the index._



<div data-search-exclude markdown="1">



URI: [idhi:slot/projects](https://idh-index.org/linkml/slot/projects)
<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [IndexContainer](../classes/IndexContainer.md) | Top-level holder for all IDHI records |  no  |






## Properties

### Type and Range

| Property | Value |
| --- | --- |
| Range | [Project](../classes/Project.md) |
| Domain Of | [IndexContainer](../classes/IndexContainer.md) |

### Cardinality and Requirements

| Property | Value |
| --- | --- |
| Multivalued | Yes |
### Slot Characteristics

| Property | Value |
| --- | --- |
| Owner | [IndexContainer](../classes/IndexContainer.md) |












## Identifier and Mapping Information





### Schema Source


* from schema: https://idh-index.org/linkml/idhi




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | idhi:projects |
| native | idhi:projects |




## LinkML Source

<details>
```yaml
name: projects
description: All Project records in the index.
from_schema: https://idh-index.org/linkml/idhi
rank: 1000
owner: IndexContainer
domain_of:
- IndexContainer
range: Project
multivalued: true
inlined: true
inlined_as_list: true

```
</details></div>