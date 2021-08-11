# Rule Updates and Additions to the A11y Evaluation Library

## Version 1.2



### Rules

|Rule Identification |Description  | Changes| Status |
|:--- |:--- |:--- |:---
|Control 11 | Unique submit buttons when multiple forms on the page | Fixing implementation bugs.  |
|HTML 3 | Role restrictions on HTML elements | New rule related limiting the roles related to a specific HTML element based on the [W3C ARIA in HTML Specification](https://www.w3.org/TR/html-aria/).  | needs review |
|WIDGET 8| Widget has required parent | Minor updates based on changes to WIDGET 9.  | needs review |
|WIDGET 9| Widget has required children | Fixed bugs in identifying owned elements and supporting the aria-busy property in ARIA 1.2.  |  needs review |
|WIDGET 13| Role does not allow an accessible name | New rule that implements ARIA 1.2 requirements to not support an accessible name for some roles. |  needs review |
|WIDGET 15| Role does not support use of a property or state | New requirements in ARIA 1.2 deprecate global properties and states, so some  |
|WIDGET 16| Deprecated properties and states | New requirements in ARIA 1.2 deprecate the use of some properties or states on any roles. |
|Widget 17| Web component on page| FAE cannot currently analyze web components for accessibility,so this will be a manual check| 


