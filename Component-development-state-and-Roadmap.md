Last updated: 21-02-2024

# Roadmap
Suggests how we prioritize components on our roadmap. As npm releases appear directly after each component is completed, they are published during the development times.

```mermaid
gantt
    title Synergy Roadmap
    dateFormat YYYY-MM-DD
    section Milestone 1
        Input (prio 1) :2023-12, 2M
    section Milestone 2
        Application shell :2024-01-15, 75d
    section Milestone 3
        Information :2024-02-15, 60d
    section Milestone 4
        Structure :2024-04-01, 45d
    section Milestone 5
        Input (prio 2) :2024-05-01, 2M
```

# Component states

|✅|🏗|⌛|
|--|--|--|
|done|in progress|todo|

## Input components (prio 1)
| component |design<br>status |development<br>status |
| -- | :--: | :--: |
| syn-button | ✅ | ✅ |
| syn-checkbox | ✅ | ✅ |
| syn-icon-button |  ✅ | ✅ |
| syn-input | ✅ | ✅ |
| syn-number-input | ✅ | ✅ |
| syn-radio<br>syn-radio-group | ✅ | ✅ |
| syn-select | ✅ | ✅ |
| syn-switch | ✅ | ✅ |
| syn-tag |  ✅ | ✅ |
| syn-text-area |  ✅ | ✅ |

## Input components (prio 2)

| component |design<br>status |development<br>status |
| -- | :--: | :--: |
| syn-auto-suggest | ⌛ | ⌛ |
| syn-file-chooser | ⌛ | ⌛ |
| syn-link | ⌛ | ⌛ |
| syn-slider | ⌛ | ⌛ |


## Structural components

| component |design<br>status |development<br>status |
| -- | :--: | :--: |
| syn-accordion | 🏗 | ⌛ |
| syn-breadcrumb | ⌛ | ⌛ |
| syn-card | 🏗 | ⌛ |
| syn-details | 🏗 | ⌛ |
| syn-dialog | 🏗 | ⌛ |
| syn-divider | ✅ | ✅ |
| syn-tab | 🏗 | ⌛ |

Non-component topics considered in this milestone:
- table-cell ()

## Info components

| component |design<br>status |development<br>status |
| -- | :--: | :--: |
| syn-alert | 🏗 | ⌛ |
| syn-badge | 🏗 | 🏗 |
| syn-icon |  ✅ | ✅ |
| syn-progress-bar | 🏗 | ⌛ |
| syn-progress-ring | 🏗 | ⌛ |
| syn-spinner | 🏗 | ⌛ |
| syn-tooltip | 🏗 | ⌛ |

Non-component topics considered in this milestone:
- Styles for bootstrapping an application ()

## Shell components
Components which define the layout for web applications  and provide basic framing elements

| component |design<br>status |development<br>status |
| -- | :--: | :--: |
| syn-drawer | ✅ | ✅ |
| syn-header | ✅ | ✅ |
| syn-menu | ✅ | ✅ |
| syn-menu-item | ✅ | ✅ |
| syn-menu-label | ✅ | ✅ |
| syn-dropdown | ✅ | ✅ |
| syn-nav-item | ✅ | 🏗 |
| syn-sidebar-navigation | ✅ | 🏗 |
| syn-topbar-navigation | ✅ | 🏗 |

Non-component topics considered in this milestone
- Typography (#269)