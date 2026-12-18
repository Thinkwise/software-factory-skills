# Multi-row task execution (XML multiselect parameter)

Loaded on demand from `thinkwise-sf-tasks`.

## When to use it

Use it when a table task must run **once for the whole selection** instead of once per selected row:
- one popup or result covering N rows,
- one transaction over the set,
- a set-based check ("only the first two are compared", "all rows must share a status").

With an ordinary table task the GUI runs the task once per selected row.

**Anti-pattern: collecting the selection in process variables.** A flow whose `execute_tab_task`
action maps in/out parameters to process variables does not carry those values from one selected row
to the next. The flow ends up with one row's values. Don't build a helper "pick" table for this
either, unless the user asks for one. The XML parameter is the platform mechanism for it.

## Setup

1. **Add a domain with data type XML.** Name it after its role, e.g. `multiselect_xml`. Validation
   then raises the warning `tsf_guideline_dom_contains_rdbms_dttp`, because the domain name contains a
   data type name. Accept it, or pick a name without "xml".
2. **Add a parameter on the task with that domain.** Make it hidden (`type_of_col` 3), with
   `task_input` true and `task_output` false. Don't bind it through `tab_task_parmtr`. Grant it in
   `role_task_parmtr_overview` like the task's other hidden parameters.
3. **Set `popup_for_each_row` = false** on the task.
4. **Set the extended property `MultiselectParameterID` to the parameter's name.**
   - The property is **application-wide, not per task**: every task with a parameter of that name
     gets the XML. So use one generic name for all multirow tasks in the application.
   - In the Software Factory it is a row in `runtime_extended_property` for each runtime configuration
     (`extended_property_id`, `property_value`, `expose_to_front_end` = true). For a deployed
     application, set it on the application in IAM.
   - On SF 2026.3+ only a person can change a runtime configuration. A connector write answers
     422 `agent_settings_person_only`, so plan this as a manual step.
5. **Keep the ordinary row-bound parameters**, e.g. the primary-key parameter bound via
   `tab_task_parmtr`. Their values per row appear as elements in the XML.

## XML shape

```xml
<rows>
  <row><feature_id>12</feature_id><other_parmtr>a</other_parmtr></row>
  <row><feature_id>15</feature_id><other_parmtr>b</other_parmtr></row>
</rows>
```

There is one `<row>` per selected row and one child element per task parameter, named by its
`task_parmtr_id`. For the parsing idiom, see `thinkwise-sf-sql-logic`'s `references/task.md`.

## Runtime limits to design around

- **The XML is filled only at execution.** It is empty in the task popup and in the task's Default
  and Layout logic. To show per-row data in a popup, hand the parsed result on to a second task, for
  example through a process flow.
- **Duplicates are not removed.** Parse with `distinct` or `group by`.
- **Rows that Context logic would disable are still included.** Re-check eligibility in the task's own
  logic.
- **Row order is XML document order.** That is not necessarily the order in which the user clicked
  the rows, so "the first two selected" means the first two in the XML.
- **An API call or a menu start sends no XML.** Fall back to the cursor-row parameter when the XML is
  empty.
- Universal UI support has been reported but not confirmed for every version. Confirm it with a
  runtime test that selects 1, 2 and 3 rows.
