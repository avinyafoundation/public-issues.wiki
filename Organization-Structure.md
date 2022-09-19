# Avinya Foundation Organization Structure

```mermaid
flowchart TB
    avinya["Avinya Foundation"]
    ops[Operations]
    tech[Technology]
    curriculum[Curriculum]
    campus[Campus]
    campus_educators[Educators]
    campus_ops[Operations]
    campus_tech[Technology]
    avinya_lead{{fa:fa-person<br>Foundation Lead}}
    ops_lead{{fa:fa-person<br>Operations Lead}}
    tech_lead{{fa:fa-person<br>Technology Lead}}
    curriculum_lead{{fa:fa-person<br>Curriculum Lead}}
    tech_team{{fa:fa-person<br>Technology Team}}
    campus_lead{{fa:fa-person<br>Campus Lead}}
    curriculum_focus_leads{{fa:fa-person<br>Curriculum Focus Leads}}
    curriculum_focus_educators{{fa:fa-person<br>Curriculum Focus Educators}}
    tech_liason{{fa:fa-person<br>Technology Liason}}
    avinya -.-> avinya_lead
    tech_lead -.-> |reports to| avinya_lead
    curriculum_lead -.-> |reports to| avinya_lead
    ops_lead -.-> |reports to| avinya_lead
    avinya --- ops
    ops --- ops_lead
    avinya --- tech
    tech --- tech_lead
    tech_team -.-> |reports to| tech_lead
    avinya --- curriculum
    curriculum --- curriculum_lead
    curriculum_focus_leads -.-> |reports to| curriculum_lead
    avinya --- campus
    subgraph avinya_campus ["∀ Avinya Campuses"]
        campus --- campus_educators
        campus_educators -.- curriculum_focus_educators
        campus --- campus_ops
        campus_ops -.- campus_lead
        campus --- campus_tech
        campus_tech -.- tech_liason
    end
    campus_lead -.-> |reports to| ops_lead
    curriculum_focus_educators -.-> |reports to| curriculum_focus_leads
    tech_liason -.-> |reports to| tech_lead

    classDef person fill:#f96;
```


This reporting outline will be used to inform the design of the Avinya Foundation technology stack.
