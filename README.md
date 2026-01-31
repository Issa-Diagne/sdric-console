# SDRIC

**Space Defense & Resilience Intelligent Console** : une console pour surveiller des satellites, repérer les menaces cyber et s'entraîner à y répondre.

Projet réalisé en équipe pendant le hackathon ActInSpace 2026, organisé à Dakar par l'ASES. J'y ai proposé l'interface.

## Les écrans

- Tableau de bord et suivi des satellites
- Menaces, communications et résilience
- Simulation d'attaques et défense autonome
- Rapports et paramètres

## La lancer

```bash
npm ci
cp .env.example .env
npm run dev      # http://localhost:8080
npm run build
```

React, TypeScript, Vite, Tailwind CSS, shadcn/ui et Recharts.

## État du projet

C'est un prototype de hackathon. Ce dépôt contient seulement l'interface : une partie des données est simulée, et certains écrans attendent un serveur (`http://localhost:8000`) qui n'est pas inclus ici. Les comptes de la page de connexion sont fictifs.
