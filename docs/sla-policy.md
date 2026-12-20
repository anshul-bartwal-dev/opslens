# SLA Policy Specification

## Required policy fields

```ts
type SlaPolicy = {
  id: string;
  name: string;
  startField: string;
  stopField: string;
  target: { value: number; unit: "minutes" | "hours" | "days" };
  calendar: "elapsed-time" | "business-hours";
  eligibleStatuses: string[];
  excludedStatuses: string[];
  excludeConditions: Array<{
    field: string;
    operator: "equals" | "not-equals" | "is-empty" | "is-not-empty";
    value?: string;
  }>;
  openCaseMode: "exclude" | "evaluate-until-now";
};
```

## Evaluation rules

1. Apply exclusions before calculating the denominator.
2. Select start and stop values only from the configured fields/events.
3. Missing start values yield `incomplete`.
4. A missing stop value follows the configured open-case mode.
5. Compare elapsed duration with the target using a documented boundary rule (duration <= target is compliant).
6. Rejected cases are not automatically excluded or breached; policy decides.
7. Report eligible, excluded, incomplete, compliant and breached counts separately.

## KPI definitions

`SLA compliance % = compliant eligible cases / eligible evaluated cases × 100`

The denominator must be explicitly labelled in the UI. Incomplete and excluded records must not disappear from audit views.
