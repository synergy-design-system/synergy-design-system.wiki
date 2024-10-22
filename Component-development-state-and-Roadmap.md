Last updated: 12-09-2024

# Roadmap
Suggests how we prioritize components on our roadmap. As npm releases appear directly after each component is completed, they are published during the development times.

```mermaid
gantt
    title Synergy Roadmap
    dateFormat YYYY-MM-DD
    section Milestone 1
        Input I : done, 2023-12, 2M
    section Milestone 2
        Application shell : done, 2024-01-15, 90d
    section Milestone 3
        Information : done, 2024-02-15, 75d
    section Milestone 4
        Structure : done, 2024-04-01, 90d
    section Milestone 5
        Input II : done, 2024-06-15, 90d
    section Milestone 6
        Driving Phase: active, 2024-09-15, 110d
    section Milestone 7
        Growing Phase II (start date unclear): crit, 2025-01-01, 6M
```

During "driving phase" the focus is on bug-fixing and improvements. The next feature driven milestone "growing phase II" is expected to start next year. The concrete date is still to be defined.

# Component states

|✅|🏗|⌛|
|--|--|--|
|done|in progress|todo|



## Driving phase
| feature | category | description | design<br>status | development<br>status |
| -- | -- | -- | :--: | :--: |
| syn-copy-button | component| new | ⌛️ | ⌛️ |
| syn-validate | component| new | 🏗 | 🏗 |
| footer | template | new | ✅ | ⌛️ |
| tag group | template | size examples and usage with filter | ✅ | ⌛️ |
| side-nav | template | fixed width navigation for rail with manual open/close behavior | 🏗 | ⌛️ |
| breadcrumb | template | usage in desktop/mobile  | ✅ | ⌛️ |
| file | template | usage in forms with feedback and status  | ✅ | ⌛️ |
| link group | template | usage of multiple links  | ✅ | ⌛️ |
| list | styles | stylings for lists | ⌛️ | ⌛️ |
| prose | styles | stylings for text | ⌛️ | ⌛️ |

## Growing phase
| feature | category | description | design<br>status | development<br>status |
| -- | -- | -- | :--: | :--: |
| semantic tokens | styles| enables better branding possibilities | ⌛️ | ⌛️ |
| tree | component | new | ⌛️ | ⌛️ |
| radio-button | component | new | ⌛️ | ⌛️ |
| button-group | component | new | ⌛️ | ⌛️ |
| skeleton | component | new | ⌛️ | ⌛️ |
| wizard / progress stepper | component | new | ⌛️ | ⌛️ |
| color-picker | component | new | ⌛️ | ⌛️ |
| date-picker | component | new | ⌛️ | ⌛️ |
| pagination | component | new | ⌛️ | ⌛️ |
| header | styles | shadow for scrolled content | ⌛️ | ⌛️ |
| navigation | styles | improve visibility | ⌛️ | ⌛️ |
| secondary colors | styles | new color palette fitting to base colors | ⌛️ | ⌛️ |
| dark mode | styles | improvements | ⌛️ | ⌛️ |
| namur NE 107 | styles | color and icons | ⌛️ | ⌛️ |
| animation | styles | improvements | ⌛️ | ⌛️ |

## Input I components
| component |design<br>status |development<br>status |
| -- | :--: | :--: |
| syn-button | ✅ | ✅ |
| syn-checkbox | ✅ | ✅ |
| syn-icon-button |  ✅ | ✅ |
| syn-input<br>type number | ✅ | ✅ |
| syn-radio<br>syn-radio-group | ✅ | ✅ |
| syn-select | ✅ | ✅ |
| syn-switch | ✅ | ✅ |
| syn-tag |  ✅ | ✅ |
| syn-text-area |  ✅ | ✅ |

## Input II components

| component |design<br>status |development<br>status |
| -- | :--: | :--: |
| syn-combobox | ✅ | ✅ |
| syn-file| ✅ | ✅ |
| syn-range | ✅ | ✅ |

Non-component topics considered in this milestone:
- syn-link (✅ | ✅)

## Structural components

| component |design<br>status |development<br>status |
| -- | :--: | :--: |
| syn-accordion | ✅ | ✅ |
| syn-breadcrumb | ✅ | ✅ |
| syn-card | ✅ | ✅ |
| syn-details | ✅ | ✅ |
| syn-dialog | ✅ | ✅ |
| syn-divider | ✅ | ✅ |
| syn-tab | ✅ | ✅ |

Non-component topics considered in this milestone:
- syn-table-cell (✅ | ✅)
- syn-table (✅ | ✅)

## Info components

| component |design<br>status |development<br>status |
| -- | :--: | :--: |
| syn-alert | ✅ | ✅ |
| syn-badge | ✅ | ✅ |
| syn-icon |  ✅ | ✅ |
| syn-progress-bar | ✅ | ✅ |
| syn-progress-ring | ✅ | ✅ |
| syn-spinner | ✅ | ✅ |
| syn-tooltip | ✅ | ✅ |


## Shell components
Components which define the layout for web applications  and provide basic framing elements

| component |design<br>status |development<br>status |
| -- | :--: | :--: |
| syn-drawer | ✅ | ✅ |
| syn-header | ✅ | ✅ |
| syn-menu<br>syn-menu-item<br>syn-menu-label  | ✅ | ✅ |
| syn-dropdown | ✅ | ✅ |
| syn-nav-item | ✅ | ✅ |
| syn-side-nav | ✅ | ✅ |
| syn-prio-nav | ✅ | ✅ |

Non-component topics considered in this milestone
- Typography (✅ | ✅)