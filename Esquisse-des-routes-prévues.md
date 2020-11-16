Ceci nous sert de brouillons pour les routes à prévoir, si notre application complète l'ensemble des récits.

```
/api
├─/users
│ │ POST : Ajout d’un utilisateur
│ └─/:accountId
│   │ GET : Informations sur un utilisateur
│   ├─/bills
│   │ │ GET : Liste des factures de l'utilisateur
│   │ └─/:billId
│   │     POST : Paiement pour une facture de l’utilisateur
│   ├─/cars
│   │   POST : Ajout d’un véhicule à l'utilisateur
│   │   GET : Liste des véhicules de l'utilisateur
│   ├─/accessPasses
│   │   POST : Ajout d’une passe d’accès pour l’utilisateur
│   ├─/parkingStickers
│   │   POST : Ajout d’une vignette de stationnement
│   └─/chargingStations
│     │ POST : Ajout de l’utilisateur au programme Recharg-UL
│     └─/:memberId
│       ├─/connect
│       │   POST : Début du chargement électrique
│       │     Query param : fastCharge
│       └─/disconnect
│           POST : Fin du chargement électrique
├─/parkingAreas
│   GET : Informations sur les zones de stationnement
├─/gateEntry
│ ├─/validateAccessPass
│ │ └─/:accessPassCode
│ │     POST : Validation d’une vignette du stationnement pour une passe
│ └─/validateCar
│   └─/:licensePlate
│       POST : Validation d’un véhicule à un utilisateur
├─/offenses
│ ├─/types
│ │   GET : Informations sur les types d’infractions
│ └─/validate
│     POST : Validation d’une infraction
├─/initiatives
│ │ POST : Ajout d’une initiative de financement
│ │ GET : Toutes les initiatives de financement
│ ├─/availableAmount
│ │   GET : Argent disponible pour les initiatives
│ └─/:initiativeCode
│     POST : Ajout d’un montant à une initiative
│     GET : Informations sur une initiative
├─/carbonCredits
│   POST : Activation ou désactivation d’un paiement mensuel de crédits carbones
│   GET : Nombre de crédits carbones
└─/reports
  ├─/profits
  │ ├─/parkingStickers
  │ │   GET : Informations (et utilisation) sur les ventes des vignettes
  │ │     Query param : year
  │ ├─/accessPasses
  │ │   GET : Informations (et utilisation) sur les ventes des accès
  │ │     Query param : year (cette année-ci [default])
  │ │     Query param : byConsumptionType (false [default])
  │ └─/offenses
  │     GET : Informations (et utilisation) sur les ventes des infractions
  │       Query param : year (cette année-ci [default])
  ├─/parkingAreas
  │   GET : Informations (et utilisation) sur les zones de stationnement
  │     Query param : reportType (monthly [default], summary, dayOfMonth)
  │     Query param : month (ce mois-ci [default])
  │     Query param : year (cette année-ci [default])
  └─/chargingStations
      GET : Informations (et utilisation) sur les stations de chargement
      Query param : reportType (monthly [default], summary, dayOfMonth)
```