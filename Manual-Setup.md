## Prerequisities

* **Python** 3.10+
* **Node.js** v22.15.0 or newer
* **cmake** v3.23 or newer
* **CUDA Toolkit** 11.7 or newer

## Backend Setup

1. **Copy environment template**

   ```bash
   cp backend/.env.example backend/.env
   ```

2. **Create and activate a virtual environment**

   ```bash
   cd backend
   python3 -m venv .venv
   source .venv/bin/activate    # Windows: .venv\\Scripts\\activate
   pip install -e .
   ```

3. **Install LEAP**

   ProjeCT relies on LLNL’s LEAP library. Follow the [LEAP installation guide](https://github.com/LLNL/LEAP/wiki) to install and build prerequisites.

   ```bash
   git clone https://github.com/LLNL/LEAP.git
   cd LEAP
   ```

   ```bash
   mv setup.py setup_torch.py
   mv setup_ctype.py setup.py
   pip install .
   ```

4. **Run the backend**

   ```bash
   chmod +x scripts/run.sh
   scripts/run.sh
   ```

   > On first run, GATE 10 datasets (\~11 GB) download automatically.

5. **View API documentation**

   * Swagger UI: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)
   * ReDoc:     [http://127.0.0.1:8000/redoc](http://127.0.0.1:8000/redoc)

## Frontend Setup

1. **Install dependencies**

   ```bash
   cd frontend
   npm install
   ```

2. **Build the application**

   ```bash
   ng serve
   ```

3. **Open in browser**

   Navigate to [http://localhost:4200](http://localhost:4200)