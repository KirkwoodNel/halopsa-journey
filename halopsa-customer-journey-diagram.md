# HaloPSA customer journey: lead to invoiced customer

A general picture of the designed HaloPSA customer journey, from a lead coming in to the customer being invoiced, with every record linked on one client record. It is a design overview, not a record of any particular HaloPSA instance.

```mermaid
flowchart TD
    subgraph S1["1. CRM / Opportunity"]
        LEAD["Lead"] --> OPP["Opportunity"]
    end

    subgraph S2["2. Quote"]
        QUOTE["Quotation raised and sent to customer"]
    end

    subgraph S3["3. Sales Order (auto-created on acceptance)"]
        SO["Sales Order created when the quote is accepted"]
        PROJ["Project deployment from Project Template"]
        AGR["Agreement / Contract creation with billing rules"]
        PO["Hardware consignment / Purchase Order (PO)"]
        SO --> PROJ
        SO --> AGR
        SO --> PO
    end

    subgraph S4["4. Project Delivery"]
        DEL["Child project tasks and milestones<br/>Time logging<br/>Budget vs actuals"]
    end

    subgraph S5["5. Billing (from three sources)"]
        B1["Recurring agreement / contract invoices"]
        B2["Project time and materials / milestone invoicing"]
        B3["Sales Order upfront / deposit amounts (and hardware)"]
    end

    subgraph S6["6. Invoiced Customer"]
        CLIENT["Invoiced customer<br/>Opportunity, quote, sales order, project, agreement, PO and invoices<br/>all linked on one client record"]
    end

    OPP --> QUOTE
    QUOTE -->|"Customer accepts"| SO
    PROJ --> DEL
    AGR --> B1
    DEL --> B2
    PO --> B3
    SO -.->|"Upfront / deposit"| B3
    B1 --> CLIENT
    B2 --> CLIENT
    B3 --> CLIENT

    classDef stage fill:#dbeafe,stroke:#2563eb,color:#111
    classDef stream fill:#fef3c7,stroke:#d97706,color:#111
    classDef billing fill:#ede9fe,stroke:#7c3aed,color:#111
    classDef done fill:#dcfce7,stroke:#16a34a,color:#111
    class LEAD,OPP,QUOTE,SO stage
    class PROJ,AGR,PO,DEL stream
    class B1,B2,B3 billing
    class CLIENT done
```

Blue: main stages. Amber: the three streams the Sales Order sets off, and project delivery. Purple: the three billing sources. Green: the invoiced customer. The dashed arrow shows upfront or deposit amounts invoiced from the Sales Order itself.

## The six stages

1. **CRM / Opportunity:** a Lead is qualified and converted into an Opportunity.
2. **Quote:** a quotation is raised from the Opportunity and sent to the customer.
3. **Sales Order (auto-created on acceptance):** when the customer accepts the quote, HaloPSA creates a Sales Order. This sets off three parallel streams:
   - Project deployment from a Project Template
   - Agreement / Contract creation, with its billing rules
   - Hardware consignment / Purchase Order (PO)
4. **Project Delivery:** engineers work through the child project tasks and milestones, log time, and track budget vs actuals.
5. **Billing (from three sources):** invoices can come from:
   - Recurring agreement / contract invoices
   - Project time and materials / milestone invoicing
   - Sales Order upfront / deposit amounts (and hardware)
6. **Invoiced Customer:** the opportunity, quote, sales order, project, agreement, PO and invoices are all linked on one client record.

Added 17 Dec 2026.

## Mobile SIMs and handsets as assets

HaloPSA ships with a default **Mobile** asset type, alongside Workstation, Laptop, Server, Network, Printer and Virtual Machine. The Mobile asset type includes an **IMEI** field.

When a customer has mobile services, record the handset and the SIM as two separate asset records:

- **Handset:** recorded as a **Mobile** asset, with its **IMEI** stored as the serial number.
- **SIM:** recorded as its own separate asset. There are two ways to do this:
  - use the same **Mobile** asset type, with custom fields for SIM number, phone number, plan name, cost and sell price; or
  - create a dedicated **SIM** asset type.

### Serialised stock items

SIM products must be set up as **serialised stock items** under **Configuration > Items and Stock Control > Stock Control**. When a serialised SIM is consigned from a sales order, HaloPSA automatically creates the individual SIM asset record with its serial number, instead of just reducing a bulk quantity.

The handset follows the same serialised-asset pattern: it is tracked by its **IMEI**, so consigning it from a sales order creates the individual handset asset with its IMEI as the serial number.

### Why split the handset and the SIM

- **Tickets:** a support ticket can be linked directly to the **handset** for a hardware fault, or to the **SIM** for a number or plan issue.
- **Recurring billing:** the quantity on a recurring invoice can be calculated automatically from the **SIM** asset count only, so handsets are not counted a second time.

### Custom fields

Custom fields are added under **Configuration > Asset Management > Asset Types > Field List**. Up to three fields on an asset type can be marked as **key fields**, and these are shown in the asset list views.

```mermaid
flowchart LR
    SO2["Sales Order<br/>serialised stock items"] -->|"Consign handset"| HS["Handset asset<br/>Mobile type<br/>Serial = IMEI"]
    SO2 -->|"Consign SIM"| SIM["SIM asset<br/>Mobile type with custom fields,<br/>or a dedicated SIM asset type<br/>Serial = SIM number"]
    HS -->|"Hardware fault"| TH["Ticket linked<br/>to the handset"]
    SIM -->|"Number or plan issue"| TS["Ticket linked<br/>to the SIM"]
    SIM -->|"SIM asset count only"| INV["Recurring invoice<br/>automatic quantity"]

    classDef order fill:#dbeafe,stroke:#2563eb,color:#111
    classDef asset fill:#fef3c7,stroke:#d97706,color:#111
    classDef ticket fill:#ede9fe,stroke:#7c3aed,color:#111
    classDef bill fill:#dcfce7,stroke:#16a34a,color:#111
    class SO2 order
    class HS,SIM asset
    class TH,TS ticket
    class INV bill
```

Added 17 Dec 2026: section on mobile SIMs and handsets as assets.
