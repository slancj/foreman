# foreman

A LangGraph project with dashboard support.

## Setup

1. Install dependencies:
```bash
uv sync
```

2. Configure your environment variables in `.env`:
```
API_KEY=your_api_key
UPSTREAM_API_URL=your_api_url
```

## Running the LangGraph Dashboard

Start the LangGraph dashboard:
```bash
langgraph dev
```

The dashboard will be available at `http://localhost:8123`

## Running the Graph Directly

```bash
python main.py
```


On nixos run: export LD_LIBRARY_PATH=$NIX_LD_LIBRARY_PATH


cd ~/Safe/Files/"Slay the Spire v2.3.4" && nix-shell -E 'with import <nixpkgs> {}; mkShell { buildInputs = [ openjdk8 ]; shellHook = "export LD_LIBRARY_PATH=${lib.makeLibraryPath [ libxxf86vm libx11 libxext libxcursor libxrandr libxi libGL openal ]}:\$LD_LIBRARY_PATH; java -jar ModTheSpire.jar"; }'