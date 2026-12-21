# Maison Lestrade-Delpont : un CRM Salesforce pour un négociant en vin bordelais

Projet portfolio construit de A à Z, du recueil des besoins jusqu'au code, sur Sales Cloud standard dans une Developer Edition.

Présentation complète du projet sur mon portfolio : [clarelle974.github.io](https://clarelle974.github.io)

> Maison Lestrade-Delpont est une entreprise fictive : un négociant bordelais de 60 salariés, 1 800 clients (cavistes, restaurants, hôtels, épiceries fines) et 4 secteurs en Gironde.

## Le problème

- Les visites des commerciaux ne sont pas planifiées : certains clients ne sont pas vus depuis 4 mois.
- Les commandes sont dictées par téléphone à l'administration des ventes, d'où des erreurs de millésime et de format.
- Les allocations de la campagne des primeurs sont réparties dans un Excel partagé : volumes promis deux fois, clients fidèles oubliés.

## Ce que fait la solution

| Épopée | Contenu | Outils |
| --- | --- | --- |
| Segmentation | Classement A/B/C des clients et fréquence de visite cible | Flow planifié, Apex par lots |
| Visites et dégustations | Compte rendu guidé, relance automatique des clients intéressés | Screen Flow, Flow déclenché, Apex invocable |
| Prise de commande | Minimum de commande, contrôle des remises | Trigger Apex, processus d'approbation |
| Campagne des primeurs | Répartition des allocations selon l'historique d'achat | Classe Apex testée |
| Ma tournée | Liste des clients à visiter cette semaine | Lightning Web Component |
| Faux ERP | Envoi des commandes et lecture du stock | API REST Node.js + SQL, Named Credential |
| Assistant IA | Préparation de visite et résumé du compte rendu | Agentforce |

## Avancement

- [x] Étape 0 : environnement (Developer Edition, Salesforce CLI, GitHub)
- [ ] Étape 1 : modèle de données et données de démo
- [ ] Étape 2 : segmentation A/B/C
- [ ] Étape 3 : visites et dégustations
- [ ] Étape 4 : prise de commande
- [ ] Étape 5 : campagne des primeurs
- [ ] Étape 6 : composant « Ma tournée »
- [ ] Étape 7 : faux ERP
- [ ] Étape 8 : assistant Agentforce et déploiement

## Structure du projet

Projet Salesforce DX standard :

- `force-app/main/default/` : les métadonnées (objets, Flows, classes Apex, LWC)
- `manifest/package.xml` : la liste des métadonnées à récupérer ou déployer
- `config/` : la configuration des orgs de travail
- `sfdx-project.json` : la configuration du projet

## Installer le projet

Prérequis : [Salesforce CLI](https://developer.salesforce.com/tools/salesforcecli) et VS Code avec le Salesforce Extension Pack.

```bash
# Se connecter à son org
sf org login web -a lestrade --set-default

# Déployer les métadonnées
sf project deploy start --manifest manifest/package.xml

# Lancer les tests Apex
sf apex run test --test-level RunLocalTests --result-format human
```

## Ressources Salesforce DX

- [Salesforce Extensions for VS Code](https://developer.salesforce.com/tools/vscode/)
- [Salesforce CLI Setup Guide](https://developer.salesforce.com/docs/atlas.en-us.sfdx_setup.meta/sfdx_setup/sfdx_setup_intro.htm)
- [Salesforce DX Developer Guide](https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_intro.htm)
- [Salesforce CLI Command Reference](https://developer.salesforce.com/docs/atlas.en-us.sfdx_cli_reference.meta/sfdx_cli_reference/cli_reference.htm)
