# Final Season

Final season is a browser based social game.

## Prerequisites before you start developing! 

- Download Node.js 22 LTS 
- Download npm (`.nvmrc` selects Node 22 with nvm)
- Python 3 (This is for geo processing)

- GDAL and Blender can be installed later. 
- Postgre will be needed later. 

## Getting started

From the repository root:
```sh
# install Node 22 if necessary 
nvm use              
npm install
npm run dev
```

Open the local URL printed by Vite. You should see a simple 3D scene. Stop the process with Ctrl+C. In a second terminal, start the placeholder backend:

```sh
npm run dev:server
```

Visit `http://localhost:2567/health` to check it. Set `PORT` to change the server port. 

```sh
npm run typecheck    # check both workspaces
npm run build        # build client and server
npm run start --workspace server  # run the built backend
```

## Layout

- `client/`: Vite, TypeScript, Three.js and Rapier dependencies.
- `server/`: TypeScript Node server (and Colyseus/PostgreSQL dependencies)
- `Datasets/`: Input data to help make the campus ! 
