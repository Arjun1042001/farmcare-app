# FarmCare - Farm Management App

A farm management web app for small and medium farmers: field records, crop seasons, drone/tractor spraying work, chemical use, farm money tracking, full farm reports, and a smart AI Advisor with a spray-mix calculator and safety tips from real field practice.

## Features
- Dashboard with live farm totals (fields, acres, spraying jobs, income, expenses)
- Fields: add fields with acres, current crop and village, with a map link (light GIS support)
- Spraying records: date, field, method (drone / tractor / hand), chemical, quantity, acres, cost
- Crop seasons: crop, season, field, sowing date, expected harvest
- Money: income and expense records with balance
- AI Advisor: crop + season + problem based smart tips, spray-mix calculator, spray safety guide
- Reports: acres sprayed, chemical used, spray cost per acre, income vs expenses
- Dark mode; records save in the user's own browser (localStorage); sample data included for demo

## Design background
Built around real agricultural field work: crop production and drone spraying operations experience (Gram Trang, India) and a B.Sc. in Agriculture. Deployed by Mallikarjunarao Nadikudi to AWS Amplify.

## Deploy
Upload index.html + manifest.json as a zip in AWS Amplify (manual deploy). Same files can be wrapped with PWABuilder for the Google Play Store.

Note: v1 Advisor is a smart rule-based tips engine inside the app. A live-AI upgrade (Amazon Bedrock via API Gateway + Lambda) is a planned next step.
