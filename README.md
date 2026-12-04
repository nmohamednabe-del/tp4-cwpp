<img width="1892" height="816" alt="Screenshot 2026-12-04 165711" src="https://github.com/user-attachments/assets/3345692e-3be3-4795-a13a-25e15898e1ea" />
<img width="1867" height="916" alt="Screenshot 2026-12-04 160142" src="https://github.com/user-attachments/assets/6337c4a7-950c-4709-bf72-695711d5363e" />
<img width="1886" height="896" alt="Screenshot 2026-12-04 153559" src="https://github.com/user-attachments/assets/89425d98-4001-43b1-806a-6d46df85903f" />
<img width="1892" height="911" alt="Screenshot 2026-12-04 153047" src="https://github.com/user-attachments/assets/ed3245af-d3c2-4c9b-a1b5-417dbd2f64d7" />
<img width="1900" height="911" alt="Screenshot 2026-12-04 055156" src="https://github.com/user-attachments/assets/748e6a59-1fa5-4e9f-b57b-07a92a5232bf" />
<img width="1898" height="872" alt="Screenshot 2026-12-03 233239" src="https://github.com/user-attachments/assets/bbc054d4-0e8e-49d1-98f7-97647d3a1ae1" />
<img width="1891" height="1015" alt="Screenshot 2026-12-03 194017" src="https://github.com/user-attachments/assets/75c5fe81-7df7-433d-be9e-86c3af14a9f3" />
<img width="1887" height="853" alt="Screenshot 2026-12-03 191012" src="https://github.com/user-attachments/assets/50c7b931-5156-4747-83dd-896344b4af5e" />
TP 4 - Du CSPM au CWPP : protéger un stockage infonuagique
Cours : 420-E05-UC - Veille technologique en cybersécurité  
Étudiant : Mohamed Baba Nabe  
Date : 4 décembre 2026
---
Partie A - Mettre en place la protection
Q1. Capture des paramètres de Defender for Storage
![Paramètres Defender for Storage](images/q1-parametres-defender.png)
(Capture montrant l'activation de Microsoft Defender for Storage uniquement sur le compte de stockage `mohamed69`, l'analyse des programmes malveillants au chargement activée et la limite mensuelle fixée à 1 Go).
Q2. Activation sur une seule ressource vs au niveau de l'abonnement
Dans le cadre de ce TP, il est essentiel d'activer Defender for Storage sur une seule ressource (`mohamed69`) afin de maîtriser strictement les coûts. L'analyse des programmes malveillants au chargement n'est pas incluse dans l'essai gratuit de 30 jours et est facturée dès le premier jour selon le volume analysé. L'activer au niveau de l'abonnement protégerait automatiquement tous les comptes existants et futurs, ce qui risquerait d'engendrer des frais imprévus ou récurrents d'environ 10 $/mois par compte oublié.
Dans une vraie PME, il serait toutefois préférable d'activer la protection au niveau de l'abonnement (ou via une stratégie Azure Policy automatisée), tout en configurant des limites mensuelles d'analyse adaptées à chaque compte. Cela garantit une couverture uniforme sans angle mort : si un employé ou un prestataire crée un nouveau compte de stockage pour un projet, celui-ci bénéficiera immédiatement de la protection contre les maliciels sans nécessiter une intervention manuelle de l'unique technicien informatique.
---
Partie B - Simuler une menace et détecter l'alerte
Q3. Résultats de l'analyse (Blob index tags)
Fichier sain (`facture-saine.txt`) : Aucune alerte n'a été déclenchée lors du téléversement, confirmant que le fichier est sain.
Fichier infecté (`facture-fournisseur.txt`) : Le fichier de test EICAR a été immédiatement intercepté par l'analyse au chargement de Defender for Storage. (Note : sur cet abonnement étudiant, l'écriture automatique des étiquettes d'index Blob dans le conteneur n'étant pas visible dans l'interface, la capture ci-dessous prouve directement la détection du fichier malveillant par l'analyseur).
![Preuve de détection du fichier EICAR](images/q3-balises-eicar.png)
Q4. Détails de l'alerte de sécurité
Élément	Votre réponse
Titre de l'alerte	Potential malware uploaded to a storage blob container
Gravité	Élevée
Ressource touchée	`mohamed69` (Groupe de ressources : `rg-cwpp-moha`)
Heure de détection	`04/12/26 06:08 AM` (dernière activité à `04/12/26 07:54 AM`)
Tactique MITRE ATT&CK indiquée	Mouvement latéral (Lateral Movement)
Actions recommandées par Defender	Supprimer immédiatement l'objet blob malveillant du conteneur, enquêter sur l'activité et l'identité à l'origine du téléversement, révoquer les clés d'accès ou jetons SAS compromis, et mettre en place une suppression ou mise en quarantaine automatisée.
Q5. Délai de détection et acceptabilité pour une PME
Entre le téléversement du fichier `facture-fournisseur.txt` (`04/12/2026 à 06:08:45 AM`) et l'heure de début de détection indiquée par Microsoft Defender pour le cloud (`04/12/26 06:08 AM`), il s'est écoulé moins d'une minute (détection quasi instantanée).
Pour une PME, ce délai est tout à fait acceptable : l'analyse s'effectue dès l'arrivée du fichier dans le conteneur `depot-fournisseurs`, bien avant qu'un employé de la comptabilité ne consulte le dossier pour traiter les factures hebdomadaires. Toutefois, pour éliminer tout risque durant ce court laps de temps, il est recommandé de coupler cette détection à une suppression automatisée.
Q6. Deux autres actions à entreprendre dans une vraie entreprise
Confinement et gestion du fournisseur : Contacter immédiatement le fournisseur concerné pour l'informer que son poste de travail ou son compte est probablement compromis, suspendre temporairement son accès au conteneur (révocation de son jeton SAS ou rotation des clés d'accès) et vérifier l'intégrité des autres fichiers qu'il a déposés récemment.
Automatisation de la remédiation (SOAR) : Configurer un flux automatisé avec Azure Event Grid et une Azure Function (ou un Logic App) déclenché dès la détection d'un fichier malveillant, afin de supprimer automatiquement le fichier infecté ou de le déplacer vers un conteneur de quarantaine isolé sans attendre l'intervention manuelle du technicien.
---
Partie C - Faire la veille
Q7. Technique MITRE ATT&CK retenue
Technique : Taint Shared Content (T1080) — associée à la tactique Mouvement latéral (Lateral Movement).
Explication : Cette technique consiste pour un attaquant à déposer ou modifier des fichiers dans un espace de stockage partagé (comme un dossier réseau ou un conteneur infonuagique) afin d'y dissimuler un code malveillant. Lorsqu'un utilisateur autorisé ouvre ce fichier par la suite, le maliciel s'exécute sur son poste et permet à l'attaquant de compromettre le réseau interne. Cela correspond exactement à notre scénario où un fournisseur compromis dépose une fausse facture infectée dans le conteneur `depot-fournisseurs` destiné aux employés de la PME.
Q8. Menace réelle récente (2025-2026)
Selon l'avis de cybersécurité AA25-071A publié par la CISA et le FBI (en collaboration avec le Centre canadien pour la cybersécurité) concernant le rançongiciel Medusa, les cybercriminels compromettent des comptes légitimes ou exploitent des services de transfert et de partage de fichiers pour diffuser des charges utiles malveillantes auprès d'organisations de toutes tailles. Cette menace vise particulièrement les PME et les secteurs critiques disposant d'équipes TI restreintes, en s'appuyant sur des fichiers piégés pour déclencher le chiffrement et l'exfiltration de données. Microsoft Defender for Storage aurait permis d'atténuer ce risque en analysant automatiquement chaque fichier déposé dans le stockage infonuagique et en détectant la charge utile avant qu'un employé ne la télécharge sur le réseau interne.
Source : CISA / Centre canadien pour la cybersécurité – #StopRansomware: Medusa Ransomware (Avis AA25-071A, mars 2025).
Q9. Limite d'une détection basée sur la signature ou la réputation
Une détection par signature ou réputation repose sur une base de données d'empreintes numériques (hash) de maliciels déjà connus et répertoriés. Sa principale limite est son incapacité à détecter les menaces inédites (zero-day) ou les maliciels polymorphes dont le code a été légèrement modifié par l'attaquant pour générer une nouvelle empreinte et contourner les bases antivirus classiques.
---
Partie D - Comparer et recommander
Q10. Tableau comparatif : Defender for Storage vs ClamAV
Critère	Microsoft Defender for Storage	ClamAV (solution libre)
Ce qui est protégé	Comptes de stockage Azure Blob (analyse au chargement et à la demande) et protection contre les activités suspectes sur les données. (Microsoft Learn, 2026)	Fichiers locaux, serveurs de fichiers, passerelles de messagerie ou flux de données envoyés à son démon (`clamd`). (Documentation officielle ClamAV)
Fonctions de détection	Analyse antimaliciel infonuagique (signatures, heuristique, apprentissage automatique) + détection d'anomalies comportementales (exfiltration, accès inhabituel). (Microsoft Learn, 2026)	Détection antimaliciel basée principalement sur les signatures (mises à jour via `freshclam`) et règles YARA ; aucune détection comportementale native sur Azure. (Documentation officielle ClamAV)
Coût (licence et exploitation)	Paiement à l'utilisation : environ 10 $/mois par compte de stockage + ~0,15 $/Go analysé (très faible coût pour de petits volumes de factures). (Page de tarification Azure, 2026)	Licence gratuite (open source GPLv2), mais engendre des coûts d'hébergement cloud (machine virtuelle ou conteneur Azure pour exécuter le moteur). (ClamAV.net)
Effort d'installation et d'entretien	Très faible : service SaaS entièrement géré, activable en quelques clics sans serveur à maintenir ni mises à jour de signatures à gérer. (Expérimentation TP4)	Élevé : nécessite de déployer une VM ou un conteneur, de coder l'intégration avec Azure Blob Storage (Event Grid/Functions) et de maintenir le système. (Documentation officielle ClamAV)
Intégration avec Azure	Native : intégration directe avec l'interface Azure, les balises d'index Blob, Microsoft Defender for Cloud et Event Grid. (Expérimentation TP4)	Aucune intégration native : demande un développement sur mesure (scripts ou architecture serverless) pour intercepter les fichiers déposés dans Azure. (Documentation officielle ClamAV)
Compétences requises dans l'équipe	Connaissances de base d'administration du portail Azure et lecture d'alertes de sécurité. (Expérimentation TP4)	Compétences avancées en administration système Linux, conteneurisation, réseautique et développement d'automatisation cloud. (Documentation officielle ClamAV)
Q11. Recommandation à la direction de la PME
Objet : Recommandation pour la sécurisation du dépôt de fichiers fournisseurs
À la suite de nos essais techniques, je recommande d'adopter Microsoft Defender for Storage pour protéger le compte de stockage utilisé par nos fournisseurs.
Dans le contexte de notre PME de 25 employés, où je suis l'unique ressource informatique et où notre budget est limité, cette solution offre le meilleur équilibre entre sécurité, simplicité et maîtrise des coûts. Contrairement à une solution libre comme ClamAV qui nécessiterait de louer un serveur dédié, de développer une intégration complexe et d'assurer une maintenance continue, Defender for Storage s'active nativement en quelques minutes. Comme nos fournisseurs ne déposent que des factures chaque semaine, le volume de données analysées restera très faible, ce qui maintiendra la facture mensuelle à un niveau prévisible et abordable (environ 10 $ par mois plus quelques cents par gigaoctet analysé), tout en fournissant des alertes claires directement dans notre console Azure.
Limite de la recommandation : Par défaut, Defender for Storage détecte et signale les fichiers malveillants, mais ne les bloque pas avant leur écriture dans le conteneur. Pour pallier cette limite, je recommande d'ajouter une règle d'automatisation gratuite ou à très faible coût (via Azure Event Grid) afin de supprimer ou isoler automatiquement tout fichier identifié comme malveillant dès la fin de son analyse.
---
Nettoyage
Q12. Preuve de suppression du groupe de ressources
![Suppression du groupe de ressources rg-cwpp-moha](images/q12-suppression-rg.png)
(Capture confirmant la suppression du groupe de ressources `rg-cwpp-moha` et la désactivation de tous les plans Defender au niveau de l'abonnement).
---
