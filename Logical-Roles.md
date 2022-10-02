# Logical Roles

To better segment our user base in the global data layer, the following dimensions will be used to uniquely determine the role of individual actors in the Avinya system.

## Dimensions

Each of the 6 dimensions used to uniquely determine the role of an actor in the system, along with its arity is outlined below:

- `Active`
    - 1:1 mapping
    - A boolean column indicating if the person is currently active with respect to Avinya
- `GlobalType`
    - 1:1 mapping
    - The overarching type of the person, with high-level concepts like `customer` and `employee`.
- `FoundationType`
    - 0:many mapping
    - The foundation-specific type of the person. Examples of this include `student`, `parent`, `educator`, `advisor`, etc.
- `Focus`
    - 0:many mapping
    - The focus area of the person, includes values like `foundation`, `vocational-1`, etc.
- `Level`
    - 0:1 mapping
    - The level of the person, this would be reduced to the lower (i.e. higher level) of many possible levels.

## Examples

- Samisa, CTO
    - `Active`: true
    - `GlobalType`: employee
    - `FoundationType`: technology
    - `Focus`: ()
    - `Level`: 700

- Avinya Foundation, Parent Organization
    - `Active`: true
    - `GlobalType`: organization
    - `FoundationType`: ()
    - `Focus`: ()
    - `Level`: 1000

- Avinya Acadamy - Bandaragama, Our first School
    - `Active`: true
    - `GlobalType`: organization
    - `FoundationType`: ()
    - `Focus`: ()
    - `Level`: 500

- Executive Team, Belongs to Avinya Foundation
    - `Active`: true
    - `GlobalType`: team
    - `FoundationType`: executive
    - `Focus`: ()
    - `Level`: 300

- Technology Team, Belongs to Avinya Foundation
    - `Active`: true
    - `GlobalType`: team
    - `FoundationType`: technology
    - `Focus`: ()
    - `Level`: 250
