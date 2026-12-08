# U.S. eBird Observation Explorer

CS571 Data Visualization project exploring bird observation patterns across the United States using the eBird Basic Dataset (2012–2025).

## Setup and Installation

### 1. Download the Project

Download Avian Trace on our **[Github repository](https://github.com/JianxinLin28/Avian-Trace)**.

### 2. Install the Database

**2.1 Full Database**

To install the full database (5.2GB), which utilizes geographic information and bird observations of the United States:

1. Navigate to our **[google drive](https://drive.google.com/drive/folders/1dYRLeSEYjXCO4iDgs1_9ARdvllL0kgPN?usp=drive_link)**
2. Download the `database.zip` file
3. Extract its three DuckDB files into `database/` at the project root.

**2.2 Demo (MA) Database**

For a quick demo (35.3MB), which uses relevant information of Massachusetts rather than the whole country:

1. Navigate to our **[google drive](https://drive.google.com/drive/folders/1dYRLeSEYjXCO4iDgs1_9ARdvllL0kgPN?usp=drive_link)**
2. Under the `MA/` folder, download the `database.zip` file
3. Extract its three DuckDB files into `database/` at the project root.

### 3. Install Dependencies

At the project root, run the following command to install the dependencies needed for executing the dashboard:

```bash
npm install
```

### 4. Start the Server

Run the following command to start the server:

```bash
npm start
```

Once the server starts successfully, it will be accessible at: http://127.0.0.1:3000

To run on another port: do

```bash
$env:PORT = 3001; npm start
```

### 5. Open the Dashboard

Open the [Dashboard](http://127.0.0.1:3000/dashboard.html) of our project and start exploring Avian Trace!

## Screenshots

The following screenshots demonstrate the main views of our dashboard:

### Task 1 - Geographic Species Richness

![Choropleth Map](screenshots/t1-choropleth-map.png)

![Bar Chart](screenshots/t1-bar-chart.png)

### Task 2 - Long-Term Observation Trends

![Heatmap](screenshots/t2-heatmap.png)

![Line Chart](screenshots/t2-line-chart.png)

### Task 3 - Holiday Observation Patterns

![Holiday Patterns](screenshots/t3-line-chart.png)

### Task 4 - Multi-Location Planning

![Itinerary Planner](screenshots/t4-planner.png)

### Integrated Dashboard

![Dashboard](screenshots/integrated.png)
