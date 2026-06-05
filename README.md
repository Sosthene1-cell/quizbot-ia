# QuizBot IA

Final project for the Building AI course

## Summary
QuizBot IA envoie 3 questions de révision par jour sur WhatsApp. L’IA corrige tes réponses et explique tes erreurs simplement. Building AI course project pour aider les étudiants à réviser 5min/jour sans stress.

## Background
Les étudiants oublient de réviser quotidiennement car c’est ennuyeux et sans feedback.
* problem 1: Pas de rappel quotidien pour étudier
* problem 2: Pas de correction instantanée des réponses
* problem 3: Réviser seul = démotivation rapide

Personal motivation: J’ai galéré aux examens faute de révision régulière. Ce sujet est important car 5min/jour marche mieux que réviser la veille.

## How is it used?
L’utilisateur reçoit un message WhatsApp à 19h avec 3 questions. Il répond par texte → l’IA corrige + explique. Utilisation à la maison, 5min par jour, le soir. Users: Étudiants 15-25 ans. Needs: Interface simple, pas d’app à installer, français/kinyarwanda.

## Data sources and AI methods
Data: 300 questions de quiz que je rédige moi-même sur maths, anglais, culture générale + datasets trivia publics.
AI methods: API OpenAI pour vérifier les réponses et générer des explications simples.
[OpenAI API](https://platform.openai.com/docs)

| Feature | Description |
| ----------- | ----------- |
| Daily Quiz | Envoie 3 questions automatiquement à 19h |
| AI Feedback | Dit si correct + explique l’erreur en 2 phrases |
| Score | Garde ton score de la semaine |

## Challenges
QuizBot ne crée pas d’examens complets et ne marche pas hors ligne.
Limitations: Nécessite internet + WhatsApp. Coût API après crédits gratuits. 
Ethical considerations: Demander consentement avant de stocker les réponses.

## What next?
1. Ajouter questions vocales pour s’entraîner à l’oral
2. Ajouter Kinyarwanda + Swahili 
3. Tableau de classement entre amis
Skills needed: API WhatsApp Business, backend Python/Node.js, base de données.
Assistance needed: Prof pour valider les questions + dev pour l’API WhatsApp.

## Acknowledgments
* Building AI course by Reaktor Innovations + University of Helsinki
* Quiz questions inspired by Khan Academy / CC BY 4.0
* OpenAI for GPT API access
