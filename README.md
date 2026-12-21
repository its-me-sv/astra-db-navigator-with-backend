# Astra DB Navigator
 
**A no-code console for managing AstraDB databases.** Create databases, keyspaces, tables, types and indexes, and edit rows, all without writing CQL.
 
🏆 **Grand Winner, DataStax AstraDB Build-a-thon (2022).** 1 of 4 finalists from 2,300+ participants across 60+ countries, with a $9,500 prize.
 
🎬 **3-minute pitch:** [youtube.com/watch?v=E60_nkq9wbI](https://www.youtube.com/watch?v=E60_nkq9wbI)

📣 **Winner announcement:** [watch from 2:21:50](https://youtu.be/H_R9E3--NLk?t=8517)
🌐 **Live app:** [astra-db-navigator.netlify.app](https://astra-db-navigator.netlify.app/)
 
## What it does
 
- **Databases:** list your Astra databases and create new ones in any available region
- **Keyspaces and tables:** create keyspaces, create and delete tables, and add or drop columns
- **User-defined types:** create and delete them, and add or rename fields
- **Indexes:** add and remove secondary indexes
- **Rows:** browse table data and insert new rows
 
## How it's built
 
- **React and TypeScript** frontend
- **Serverless backend:** 23 Netlify Functions proxy the Astra DevOps API and the Stargate REST API
- **Credentials stay out of the browser.** Your Astra token goes through the functions, never straight from the browser to DataStax.
 
## Run it locally
 
```bash
git clone https://github.com/its-me-sv/astra-db-navigator-with-backend.git
cd astra-db-navigator-with-backend
npm install
npx netlify dev
```
 
`netlify dev` serves the app and the functions together on one local port.
 
## Tech stack
 
React · TypeScript · styled-components · Netlify Functions · Astra DevOps API · Stargate REST API · Apache Cassandra (AstraDB)
 
> **Note:** This is an independent project. It is not part of DataStax's cloud offering.
 
