# SAPC4CSDK

SAP Cloud for Customer (C4C) SDK solution project, exported from the `PRD05` tenant.

## Layout

```
PRD05/Y1WQ4AMSY/
  Y1WQ4AMSY.myproj, Y1WQ4AMSY_.sln   Copernicus/SDK project and solution
  BO/, Custom/BO, Custom/BCO         Custom business objects, ABSL scripts, business configuration objects
  Extension/                         Extensions of standard BOs (Activity, Complaints, Customer, ...) and their UIs
  *.uicomponent / *.xuicomponent     UI components (OWLs, quick creates, thing inspectors, embedded components)
  *.xodata                           OData service definitions (Activity, Customer, Leads, Ticket, ...)
  WebService/                        External integrations (WSDLs): Orbis, CAQ, PriceFX, MDG, SharePoint, Atlassian, ...
  ReuseLibs/                         Shared ABSL libraries
  XLS_*_OWL.FLDR/                    Excel/code-list data folders
  STABLE_ANCHORS/                    Generated UI anchors
```

## Project details

- Project type: `CopernicusProject`, deployment unit `CUSTOMER_RELATIONSHIP_MGMT`
- Runtime namespace prefix: `Y1WQ4AMSY_`
- Compiler version: `1302_FP15`

## Usage

Open `PRD05/Y1WQ4AMSY/Y1WQ4AMSY_.sln` in the SAP Cloud Applications Studio (Visual Studio) and sync with the tenant.

## Security notes

- Do not commit credentials. Integration secrets must come from communication arrangements or configuration parameters, not literals.
- `ReuseLibs/OrbisWebServiceUtils-Function-openSession.absl` contains a commented-out password; remove it and rotate the credential.
- Per-user files (`*.suo`) are git-ignored.
