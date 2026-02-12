```mermaid
flowchart TD
  A[AUTHORISE LCN] --> B{VAL.CONSULTE ?}
  B -- Oui --> Z[STOP]
  B -- Non --> C[Lire statut/motif/FT.ID]

  C --> D{Statut=4 & motif ?}
  D -- Oui --> D1[Statut=6] --> D2[OFS Delete LCN.IN.REJET] --> U[UPDATE]
  D -- Non --> E{Statut=3 & motif ?}
  E -- Oui --> E1[Statut=6] --> U
  E -- Non --> F{Statut=5 & motif ?}
  F -- Oui --> F1[OFS Reverse LCN.IN.REVERSE] --> F2[Statut=6] --> U
  F -- Non --> G{(6 ou 3) & motif vide ?}
  G -- Oui --> G1[CREATE.FT Toilettage] --> G2{DB=Anomalie ?}
  G2 -- Oui --> G3[Statut=6 + motif 101] --> U
  G2 -- Non --> G4[Statut=8] --> U

  U --> H{Statut=6 & motif ?}
  H -- Oui --> H1[Lire CODE_REJET] --> H2{COMM=O ?}
  H2 -- Oui --> H3[Prélèvement LCNSIMTIMP] --> I[Fin]
  H2 -- Non --> I
  H -- Non --> I
```