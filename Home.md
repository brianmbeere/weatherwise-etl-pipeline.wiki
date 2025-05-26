# WeatherWise ETL Pipeline - Project Wiki

## Overview
**WeatherWise** is an ETL (Extract, Transform, Load) pipeline designed to fetch, process, and store weather data from the OpenWeatherMap API. Built with Python and Apache Spark, the pipeline is optimized for scalability and efficient large-scale weather data analysis across multiple cities.

---

## Current Features

### Extraction
- Fetches real-time weather data for specified cities using the OpenWeatherMap API.

### Transformation
- Cleans and structures raw weather data into a format suitable for analysis.

### Loading
- Stores processed data in Parquet format using Apache Spark for efficient querying and storage.

### Scalability
- Utilizes Apache Spark to handle large-scale weather data processing.

### Project Structure
- **config/**: Contains configuration files (e.g., `config.yaml` for API keys).
- **data/raw/**: Stores raw weather data in Parquet format.
- **data/processed/**: Contains processed and transformed data.
- **etl/extract.py**: Handles data extraction from OpenWeatherMap API.
- **etl/transform.py**: Transforms raw data into a structured format.
- **etl/load.py**: Loads transformed data into storage.
- **pipeline.py**: Main script to orchestrate the ETL pipeline.
- **tests/**: Includes unit tests for the extract module (`test_extract.py`).
- **requirements.txt**: Lists Python dependencies.
- **README.md**: Project documentation.

### Example Output
- **Raw Data**: Stored in `data/raw/weather_data.parquet`.
- **Processed Data**: Found in `data/processed/`.

---

## Future Features (Planned)

### Batch City Weather Extraction
- **Planned:** Add the ability for the pipeline to read a list of cities (e.g., from a file or user input).
    - The extraction module will loop through the city list, fetch weather data for each, and store the results in a structured, scalable format.

### Data Visualization Dashboard
- **Planned:** Develop an interactive dashboard to display the extracted and processed weather data.
    - Users will be able to visually explore weather trends and insights for multiple cities.

---

## Usage

### Prerequisites
- Python 3.8 or higher
- Apache Spark
- OpenWeatherMap API key

### Installation & Configuration
1. Clone the repository:
    ```sh
    git clone https://github.com/your-username/weatherwise-etl-pipeline.git
    cd weatherwise-etl-pipeline
    ```
2. Install dependencies:
    ```sh
    pip install -r requirements.txt
    ```
3. Configure your API key in `config/config.yaml`:
    ```yaml
    apiKey: "your_api_key_here"
    ```

### Running the Pipeline
```sh
python pipeline.py
```

### Testing
Run unit tests with:
```sh
pytest tests/
```

---

## License
This project is licensed under the MIT License.

---

## Acknowledgments
- OpenWeatherMap API
- Apache Spark

---
