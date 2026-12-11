# Liste blanche des sources (vérifiées le 11/12/2026)

Chaque source est identifiée par un code. Les agents n'ont le droit de citer que ces sources.

S01 — INSEE, Insee Première n° 2120, « Les TIC dans les entreprises en 2025 », juillet 2026. https://www.insee.fr/fr/statistiques/9025878
Faits : en 2025, 18 % des entreprises de 10 salariés ou plus implantées en France déclarent utiliser au moins une technologie d'IA, 8 points de plus qu'en 2024 ; moyenne UE : 20 %. Taux multiplié par trois depuis 2023. La moitié des entreprises qui n'utilisent pas l'IA évoquent le manque d'expertise ; plus de la moitié des utilisatrices disent être freinées par un manque d'expertise. Entreprises de 10 à 49 salariés : 15 % en 2025 (5 % en 2023).

S02 — INSEE, Insee Première n° 2061, « Les TIC dans les entreprises en 2024 », juillet 2025. https://www.insee.fr/fr/statistiques/8604126
Faits : en 2024, 10 % des entreprises (6 % en 2023) ; 33 % des entreprises de 250 salariés ou plus ; sept entreprises sur dix acquièrent leurs logiciels d'IA dans le commerce, prêts à l'emploi.

S03 — CNIL, « Comment déployer une IA générative ? La CNIL apporte de premières précisions », 18 juillet 2024. https://cnil.fr/fr/comment-deployer-une-ia-generative-la-cnil-apporte-de-premieres-precisions
Faits : l'IA dite « générative » désigne les systèmes capables de créer des contenus (texte, code informatique, images, musique, audio, vidéos, etc.). Six recommandations : partir d'un besoin concret ; encadrer les usages (usages permis et interdits, par exemple ne pas saisir de données personnelles) ; tenir compte des limites du système ; choisir un système robuste et un mode de déploiement sécurisé (privilégier des systèmes locaux, sécurisés et spécialisés ; vérifier si un fournisseur externe réutilise les données) ; former et sensibiliser les utilisateurs ; mettre en œuvre une gouvernance adaptée (DPO, RSSI, métiers associés dès le départ).

S04 — CNIL, « Les questions-réponses de la CNIL sur l'utilisation d'un système d'IA générative », 18 juillet 2024. https://cnil.fr/fr/les-questions-reponses-de-la-cnil-sur-lutilisation-dun-systeme-dia-generative
Faits : les modèles génératifs ne sont pas des bases de connaissance et obéissent à une logique probabiliste ; ils peuvent produire des résultats inexacts mais plausibles (hallucinations). Le mode de déploiement (sur site, cloud, API) dépend du cas d'usage et des données. Pour des données personnelles ou une documentation sensible ou stratégique (par exemple pour un RAG), il semble généralement plus opportun et plus sécurisé de privilégier le déploiement sur site. Avec une API, le fournisseur garde la main sur le système : éviter d'y saisir des données personnelles et examiner le contrat.

S05 — CNIL, « Bac à sable IA et services publics : les recommandations de la CNIL aux lauréats », mars 2025. https://cnil.fr/sites/cnil/files/2025-04/bac_a_sable_recommandations.pdf
Faits : un service public de l'emploi a utilisé, pour un outil de recommandation de formations, un grand modèle de langage alimenté en RAG, basé sur un modèle ouvert déployé sur site, choisi après une étude comparative de modèles.

S06 — ANSSI, « Recommandations de sécurité pour un système d'IA générative », guide ANSSI-PA-102, 29 avril 2024. https://messervices.cyber.gouv.fr/guides/recommandations-de-securite-pour-un-systeme-dia-generative
Faits : le guide couvre la sécurisation d'un système d'IA générative, de l'entraînement au déploiement en production ; trois phases : entraînement, intégration et déploiement, production. Selon le Journal du Net (S07), une trentaine de recommandations et trois types de menaces : manipulation de l'IA, infection des données d'entraînement, exfiltration d'informations.

S07 — Journal du Net, « Comment sécuriser son IA générative : les conseils de l'Anssi », 2024. https://www.journaldunet.com/intelligence-artificielle/1530211-comment-securiser-son-ia-generative-les-conseils-de-l-anssi/

S08 — Lewis P. et al., « Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks », NeurIPS 2020 (arXiv 2005.11401, mai 2020). https://arxiv.org/abs/2005.11401
Faits : le RAG combine une mémoire paramétrique (modèle de langage pré-entraîné) et une mémoire non paramétrique (index de documents interrogé par un moteur de recherche) ; sans mémoire externe, les modèles peuvent halluciner et peinent à citer leurs sources ou à mettre à jour leurs connaissances ; la mémoire externe peut être remplacée pour mettre à jour les connaissances.

S09 — « Building effective agents » (article d'ingénierie), 19 décembre 2024. https://www.anthropic.com/engineering/building-effective-agents
Faits : workflows = systèmes où les LLM et les outils sont orchestrés par des chemins de code prédéfinis ; agents = systèmes où les LLM dirigent dynamiquement leurs propres processus et l'usage de leurs outils ; chercher la solution la plus simple possible ; les workflows offrent prévisibilité et cohérence pour des tâches bien définies.

S10 — Linux Foundation, « Linux Foundation Announces the Formation of the Agentic AI Foundation (AAIF) », 9 décembre 2025. https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation
Faits : le Model Context Protocol (MCP), publié en open source en novembre 2024, est un protocole standard pour connecter des modèles d'IA à des outils, des données et des applications ; plus de 10 000 serveurs MCP publiés ; confié à l'Agentic AI Foundation, dirigée par la Linux Foundation.

S11 — OWASP, « Top 10 for LLM Applications 2025 ». https://genai.owasp.org/llm-top-10/
Faits : LLM01 injection de prompt (premier risque) ; LLM02 divulgation d'informations sensibles ; LLM06 agentivité excessive ; LLM08 faiblesses des vecteurs et des embeddings (systèmes RAG) ; LLM09 désinformation.

S12 — DGE, « Le Règlement européen sur l'intelligence artificielle : publics concernés, dates clés ». https://www.entreprises.gouv.fr/decryptages-de-nos-experts/le-reglement-europeen-sur-lintelligence-artificielle-publics-concernes
Faits : 1er août 2024, entrée en vigueur ; 2 février 2025, interdiction des systèmes à risque inacceptable ; 2 août 2025, règles pour les modèles d'IA à usage général et désignation des autorités compétentes.

S13 — Commission européenne, « L'Omnibus de l'IA entre en vigueur », 27 juillet 2026. https://digital-strategy.ec.europa.eu/fr/news/ai-omnibus-enters-force
Faits : le règlement (UE) 2026/1744 reporte les règles des systèmes à haut risque de l'annexe III au 2 décembre 2027.

S14 — Règlement (UE) 2024/1689 (AI Act), article 50. https://artificialintelligenceact.eu/fr/article/50/
Faits : art. 50(1) : les personnes doivent savoir qu'elles interagissent avec une IA (obligation du fournisseur) ; art. 50(4) : les déployeurs d'un système qui génère des textes publiés pour informer le public sur des questions d'intérêt public indiquent que le texte a été généré par une IA, sauf examen humain ou contrôle éditorial avec responsabilité éditoriale assumée.

S15 — ActuIA, « Calendrier AI Act : ce qui s'applique, ce que l'omnibus reporte », 6 octobre 2026. https://www.actuia.com/actualite/calendrier-ai-act-ce-qui-sapplique-ce-quelomnibus-reporte/
Faits : pratiques interdites et maîtrise de l'IA (art. 4) depuis le 2 février 2025 ; modèles à usage général depuis le 2 août 2025 ; transparence (art. 50) depuis le 2 août 2026 ; règlement 2026/1744 publié au JOUE le 24 juillet 2026 ; haut risque annexe I au 2 août 2028.

S16 — Mistral AI, « Mistral Small 4 ». https://mistral.ai/fr/news/mistral-small-4
Faits : publié sous licence Apache 2.0 ; plusieurs modèles ouverts sont sous licence Apache 2.0.

S17 — Ministère de l'Économie, « Osez l'IA : un plan pour diffuser l'IA dans toutes les entreprises ». https://www.economie.gouv.fr/node/3235980
Faits : objectifs 2030 : 100 % des grands groupes, 80 % des PME et ETI, 50 % des TPE ; diagnostics Data IA avec prise en charge de 40 % du coût.

S18 — France Num, « Solutions d'IA pour PME (et ETI) : consultez le catalogue de la DGE et Hub France IA », 31 juillet 2026. https://www.francenum.gouv.fr/guides-et-conseils/intelligence-artificielle/comprendre-et-adopter-lia/solutions-dia-pour-pme-et
Faits : catalogue officiel de 88 entreprises d'IA sélectionnées sur références clients vérifiées ; copilotes métiers, plateformes RAG ; mobilisable dans le cadre du Diag Data IA de Bpifrance.

S19 — Règlement (UE) 2026/1744, nouvel article 4 « Maîtrise de l'IA ». https://artificialintelligenceact.eu/fr/ai-act-explorer/digital-omnibus/
Faits : fournisseurs et déployeurs prennent des mesures pour développer la maîtrise de l'IA de leur personnel, selon connaissances, expérience, formation et contexte ; pas d'obligation de garantir un niveau spécifique ; soutien de la Commission et des États membres, notamment aux PME.

S20 — Règlement (UE) 2024/1689, article 5 « Pratiques interdites ». https://artificialintelligenceact.eu/fr/article/5/
Faits : manipulation subliminale ou trompeuse ; exploitation des vulnérabilités ; notation sociale ; reconnaissance des émotions au travail et à l'école (sauf raisons médicales ou de sécurité) ; catégorisation biométrique sensible ; moissonnage d'images faciales. Deux interdictions ajoutées par l'omnibus s'appliquent à partir du 2 décembre 2026.

S21 — Règlement (UE) 2024/1689, article 99 « Sanctions ». https://artificialintelligenceact.eu/fr/article/99/
Faits : pratiques interdites : jusqu'à 35 M EUR ou 7 % du CA mondial (le plus élevé) ; autres obligations dont art. 50 : jusqu'à 15 M EUR ou 3 % ; pour les PME, le montant le plus faible s'applique.

S22 — OWASP, « LLM01:2025 Prompt Injection ». https://genai.owasp.org/llmrisk/llm01-prompt-injection/
Faits : injection de prompt = entrées qui modifient le comportement ou les réponses du modèle de façon non voulue ; directe (saisie de l'utilisateur) ou indirecte (contenu externe lu par le modèle).

S23 — DGE, « Renforcement du plan national Osez l'IA pour sensibiliser les entreprises ». https://www.entreprises.gouv.fr/espace-presse/renforcement-du-plan-national-osez-lia-pour-sensibiliser-les-entreprises
Faits : la plateforme « Accélérez avec l'IA » (Bpifrance) présente plus de 75 exemples concrets de déploiement de l'IA, avec des témoignages de dirigeants.
