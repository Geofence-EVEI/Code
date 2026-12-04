# Geofence

**Website:** https://Geofence-EVEI.github.io/Geofence/

Draw track boundaries on the website and send the selected track to the car through Supabase.

## Repository layout

| Folder / file | Purpose |
|---|---|
| `website/` | Website source (`index.html)); deployed with GitHub Pages |
| `supabase/` | Database schema and Supabase setup |
| `pico_code/` | Raspberry Pi Pico firmware and CMake project |
| `computer_end/` | Laptop-side Python program and its environment template |
| `.github/workflows/` | GitHub Actions deployment workflow |
| `.vscode/` | Repository-level editor settings |

## How the system works

```
Website -> Supabase -> computer_end/computer_end_code.py
        -> coordinates.csv -> Raspberry Pi Pico
```

1. Draw and save the outer and inner boundaries on the website.
2. Select a track and send it to the car.
3. The laptop program reads the active boundaries from Supabase, writes them to `coordinates.csv`, and sends them to the Pico.
4. The Pico runs the received track boundaries.

## Using the website

Open the [Geofence website](https://Geofence-EVEI.github.io/Geofence/). Create or load a track, then use **Send Track to Car** to set the active boundaries.

## Running the laptop program

1. Copy `computer_end/.env.example` to `computer_end/.env`.
2. Fill in the Supabase URL and anon key.
3. Install the Python dependencies required by the laptop program (including `pyserial`).
4. From the repository root, run:

```bash
python computer_end/computer_end_code.py
```

The program stores its CSV beside the Python script by default. Restart it after sending a new track to the car.

## Supabase

The database setup is in `supabase/schema.sql`. Run it in the Supabase SQL Editor when setting up the database.

## Raspberry Pi Pico

Open `pico_code/` as the Pico SDK / CMake project in VS Code. The firmware communicates with the laptop program over USB serial.

## Important

Never commit the real `.env` file or a Supabase service-role/secret key. Use the public anon key with the database policies configured for this project.
