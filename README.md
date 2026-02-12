``` mermaid
flowchart TD
  A[AUTHORISE.ROUTINE<br/>TNA.MDP.TOIL.CHQ.CONF.CI] --> B[SAVE.PARAM + init fichiers]
  B --> C{VAL.CONSULTE vide ?}
  C -- Non --> Z[RETURN]
  C -- Oui --> D[Lire statut, motif, FT.ID]

  D --> E{PGM.VERSION = ,FORC.PAI7 ?}
  E -- Oui --> F[CREATE.FT + compte forcage]
  F --> F2{Compte DB != anomalie ?}
  F2 -- Oui --> S8[STATUT=8 + UPDATE.TABLE + efface motif]
  F2 -- Non --> K[Fin branche forcage]

  E -- Non --> G{STATUT=4 & motif ?}
  G -- Oui --> GD[STATUT=6 + UPDATE.TABLE + OFS Delete FT]
  G -- Non --> H{STATUT=3 & motif ?}
  H -- Oui --> H6[STATUT=6 + UPDATE.TABLE]
  H -- Non --> I{STATUT=5 & motif ?}
  I -- Oui --> IR[OFS Reverse FT + STATUT=6 + UPDATE_TABLE]
  I -- Non --> J{(STATUT=6 ou 3) & motif vide ?}

  J -- Oui --> J1[CREATE.FT]
  J1 --> J2{Compte DB = anomalie ?}
  J2 -- Oui --> J6[STATUT=6 + motif=101 + UPDATE_TABLE]
  J2 -- Non --> J8[STATUT=8 + UPDATE_TABLE]

  J -- Non --> L{STATUT=6 & motif non vide ?}
  L -- Oui --> LC[Lire CODE.REJET<br/>si COMM=O => prélèvement COMCHQREJ1]
  LC --> M{STATUT=6 & nb motifs > 1 ?}
  M -- Oui --> MR[OFS Reverse + UPDATE_TABLE]
  M -- Non --> N[Fin]

  GD --> N
  H6 --> N
  IR --> N
  S8 --> N
  K --> 

```