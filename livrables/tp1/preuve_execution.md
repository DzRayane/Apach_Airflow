# TP 1 — Preuve d'exécution

## État des exécutions (API Airflow)

Exécutions manuelles du DAG `tp1_premier_dag` en **success**.

> Note : les exécutions initiales ont été faites sous l'ancien identifiant `tp2_premier_dag` avant renommage.

## État des 3 tâches

| Tâche               | État    |
|---------------------|---------|
| extraire_donnees    | success |
| transformer_donnees | success |
| charger_resultat    | success |

## Extraits des logs

**extraire_donnees :**
```
Données extraites : ['alice', 'bob', 'charlie']
```

**transformer_donnees :**
```
Données transformées : ['ALICE', 'BOB', 'CHARLIE']
```

**charger_resultat :**
```
Résultat chargé avec succès : ['ALICE', 'BOB', 'CHARLIE']
Pipeline terminé.
```

## Capture d'écran

Voir `preuve_execution.png` : vue Graph du DAG avec les 3 tâches en **success** (vert).
