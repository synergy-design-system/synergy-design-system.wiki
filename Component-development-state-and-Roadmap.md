Last updated: 13-12-2024

# Roadmap
Suggests how we prioritize components on our roadmap. As npm releases appear directly after each component is completed, they are published during the development times.

```mermaid
gantt
    title Synergy Roadmap
    dateFormat YYYY-MM-DD
    section M1
        Input I : done, 2023-12, 2M
    section M2
        Application shell : done, 2024-01-15, 90d
    section M3
        Information : done, 2024-02-15, 75d
    section M4
        Structure : done, 2024-04-01, 90d
    section M5
        Input II : done, 2024-06-15, 90d
    section M6
        Driving Phase: active, 2024-09-15, 2025-05-31
    section M7
        Growing Phase 1: 2025-06-01, 7M
    section M8
        Growing Phase 2: 2026-01-01, 6M
```
During the **Driving Phase**, the focus is on integrating **Synergy** into SICK projects and products. This involves supporting stakeholders in implementing Synergy into their products, addressing bug fixes, and making minor improvements.

The next feature-driven milestone, **Growing Phase**, is anticipated to begin in mid-2025, with the exact start date yet to be determined.

# Component states

|✅|🏗|⌛|
|--|--|--|
|done|in progress|todo|



## Driving phase
| feature | category | description | design<br>status | development<br>status |
| -- | -- | -- | :--: | :--: |
| syn-validate | component| new | ✅ | ✅ |
| footer | template | new | ✅ | ✅ |
| side-nav | component | fixed width navigation for rail with manual open/close behavior | 🏗 | ⌛️ |
| breadcrumb | template | usage in desktop/mobile  | ✅ | ✅ |
| header | component | compact header | ✅ | ✅ |
| file | template | usage in forms with feedback and status  | ✅ | ✅ |
| link list | component/styles | usage of multiple links  | ✅ | ✅ |

## Growing phase 2
| feature | category | description | design<br>status | development<br>status |
| -- | -- | -- | :--: | :--: |
| tag group | template | size examples and usage with filter | ✅ | ⌛️ |
| list | styles | stylings for lists | ⌛️ | ⌛️ |
| prose | styles | stylings for text | ⌛️ | ⌛️ |
| syn-copy-button | component| new | ⌛️ | ⌛️ |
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