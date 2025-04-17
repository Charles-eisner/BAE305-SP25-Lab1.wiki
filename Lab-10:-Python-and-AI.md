# Lab 10: Python and AI

Written by Jake Miller and Charlie Eisner

Turned in on 4/17/2025

## Introduction

The purpose of this lab is to explore the capabilities of AI to integrate data, write code, and develop an app. As AI becomes more advanced, it is becoming a tool that can be utilized by those with preliminary coding knowledge to develop Python functions and web apps quickly and effectively. This lab uses a large language model (LLM) AI to accomplish such tasks. Starting with unorganized water station data, a Python code using Pandas-- a library that allows for the access and manipulation of data-- was created with the guidance of AI. This code, which included graph creation and map referencing, was then integrated into an app using streamlit. 


## Materials

* A Computer with internet access
* A Python compiler and IDE


## Methods


### Assembly Procedures

To prepare for the AI data analysis demands of this lab, an AI model and a Python environment both needed to be chosen. ChatGPT’s o3-mini-high model was selected, as it is a model intended for coding and logic, per OpenAI. The model was asked to track and record every prompt used in the chat for the duration of the lab, as well as the goal of each prompt. These recordings are summarized in Table 1 in the Results section. 

After selecting the LLM, Google Colab was selected as the Python environment for the lab. Visual Studio Code was considered, as it is a more robust program for long-term projects, but Colab is better suited for this short-term data management lab. Once both of these tools were selected, the datasets for the lab were downloaded and previewed to gain an understanding of the information they could portray and how they might best be organized and manipulated. The station.csv sheet provided the locations and names of several water sampling sites, while the narrowresult.csv provided sampling data from those locations. 


### Test Materials

* ChatGPT o3-mini-high
* Google Colab 
* Streamlit
* Datasets 
** Station.csv
** Narrowresult.csv


### Test Procedures

To begin working with the data, the dataset for the station locations was used to create a map depicting the location of these sites, along with listing their name and location. ChatGPT was first provided with some background on the lab and then asked to write a Python script to filter the water sampling sites and display their location information. For Colab to access the data, the file was uploaded to Google Drive and referenced from that location. Along with creating a path for file access, the pandas library was imported at the beginning of this script. The list and map were successfully generated after telling ChatGPT to reference the longitude and latitude columns to prepare the map. An HTML was created to open the map in a new window, which is seen in Figure 2. Prompts 3-10 in Table 1 correspond to this part of the lab.

Next, the dataset with the water quality test results was downloaded and used to create a line plot capable of depicting any desired water quality metric over time among all of the different sampling sites. Generating this line plot took several iterations, as extra parameters, such as which columns to reference, needed to be specified for the AI.  Once the first plot was generated, the code was modified so that multiple plots of the user's choice could be requested at once. Prompts 11-17 were used for this part of the lab, and a depiction of the line plot program can be seen in Figure 3.

Finally, both datasets were combined to create an app in Streamlit. Before generating any code for the app, a Streamlit account was first created, along with a corresponding Github repository to help house the app. After this, ChatGPT was asked to generate an app via the Streamlit Python libraries with the ability for a user to search for certain water quality contaminants, generate a map, and display a line plot. This also took several iterations to properly generate the app, as the map was not displaying correctly. Rather than approaching that issue methodically, ChatGPT was instructed to “try again” three times. It eventually worked. The app is depicted in Figure 4. Prompts 18-24 were used for this part of the lab. The links to the repository and app can be found below in the Results section (Disclaimer: the app no longer works, but Dr. Jarro said not to worry about it :D) 


## Results

<img width="468" alt="image" src="https://github.com/user-attachments/assets/3250014d-875d-47fe-b243-62a0f5eb6039" />

Table 1: Prompts used in Chat GPT o3-mini-high for this lab

~~~ cpp
import pandas as pd
import folium

# Mount Google Drive
try:
    from google.colab import drive
    drive.mount('/content/drive')
except ImportError:
    print("Not running in Google Colab; skipping Google Drive mount.")

def get_unique_site_locations(csv_file):
    """
    Accesses the water quality database from a CSV file, filters for water quality measurement sites using
    the 'MonitoringLocationName' column for the site name and 'LatitudeMeasure' & 'LongitudeMeasure' columns for location,
    and returns unique rows with these details.

    Parameters:
        csv_file (str): Path to the CSV file containing the water quality station database.

    Returns:
        pd.DataFrame: DataFrame containing unique site names along with their latitude and longitude.
    """
    # Load the CSV file into a DataFrame
    df = pd.read_csv(csv_file)

    # Define the required columns
    required_columns = ["MonitoringLocationName", "LatitudeMeasure", "LongitudeMeasure"]

    # Verify that all required columns are present
    for col in required_columns:
        if col not in df.columns:
            raise ValueError(f"Required column '{col}' not found in CSV file. Found columns: {df.columns.tolist()}")

    # Filter and remove duplicate rows based on the required columns
    unique_sites = df[required_columns].drop_duplicates()

    return unique_sites

def display_unique_site_locations(csv_file):
    """
    Displays unique water quality measurement site location information from the provided CSV file.

    Parameters:
        csv_file (str): Path to the CSV file.
    """
    try:
        unique_sites = get_unique_site_locations(csv_file)
        print("Unique Water Quality Measurement Sites and their Location Information:")
        print(unique_sites.to_string(index=False))
    except Exception as e:
        print(f"An error occurred: {e}")

# Example usage:
if __name__ == "__main__":
    # Update this path to the location of your 'station.csv' file in Google Drive.
    csv_path = '/content/drive/My Drive/Colab Notebooks/station.csv'
    display_unique_site_locations(csv_path)
def create_station_map(csv_file):
    """
    Creates an interactive map with markers for every water quality station in the CSV database.

    Parameters:
        csv_file (str): Path to the CSV file containing station data.

    Returns:
        folium.Map: A folium Map object with station markers.
    """
    # Read the CSV file
    df = pd.read_csv(csv_file)

    # Define required columns
    required_columns = ["MonitoringLocationName", "LatitudeMeasure", "LongitudeMeasure"]

    # Verify that all required columns exist
    for col in required_columns:
        if col not in df.columns:
            raise ValueError(f"Required column '{col}' not found in CSV file. Found columns: {df.columns.tolist()}")

    # Remove duplicate entries
    df_unique = df[required_columns].drop_duplicates()

    # Compute the average latitude and longitude to center the map
    avg_lat = df_unique["LatitudeMeasure"].mean()
    avg_lon = df_unique["LongitudeMeasure"].mean()

    # Create a folium map centered at the average location
    m = folium.Map(location=[avg_lat, avg_lon], zoom_start=8)

    # Add markers for each station
    for _, row in df_unique.iterrows():
        station_name = row["MonitoringLocationName"]
        lat = row["LatitudeMeasure"]
        lon = row["LongitudeMeasure"]
        folium.Marker(
            location=[lat, lon],
            popup=station_name,
        ).add_to(m)

    return m

if __name__ == "__main__":
    # Update this path to the location of your CSV file in Google Drive.
    csv_path = '/content/drive/My Drive/Colab Notebooks/station.csv'

    # Create the map and save it as an HTML file
    station_map = create_station_map(csv_path)
    station_map.save("station_map.html")
    print("Map has been created and saved as 'station_map.html'.")

~~~

Figure 1: Code for sorting station locations and generating the station map.

<img width="468" alt="image" src="https://github.com/user-attachments/assets/405241f3-6f49-4849-8465-cca0d6644a02" />

Figure 2: Station Map

~~~ cpp

import pandas as pd
import matplotlib.pyplot as plt

# Mount Google Drive (only works in Google Colab)
try:
    from google.colab import drive
    drive.mount('/content/drive')
except ImportError:
    print("Not running in Google Colab; skipping Google Drive mount.")

def plot_variable_over_time(csv_file, variable):
    """
    Reads the water quality test results CSV file, filters for a specified water quality variable,
    aggregates the data by month for each site (using the mean), and plots the monthly average values
    over time for each site.

    Parameters:
        csv_file (str): Path to the CSV file containing water quality test results.
        variable (str): The water quality variable to look at (e.g., "pH", "Magnesium").
    """
    # Load the CSV file
    df = pd.read_csv(csv_file)

    # Define required columns
    required_columns = [
        'MonitoringLocationIdentifier',      # Site identifier
        'ActivityStartDate',                 # Date/time of measurement
        'CharacteristicName',                # Water quality characteristic (Column L)
        'ResultMeasureValue',                # Measured value (Column N)
        'ResultMeasure/MeasureUnitCode'      # Unit of measurement (Column O)
    ]
    for col in required_columns:
        if col not in df.columns:
            raise ValueError(f"Missing required column: {col}. Available columns: {df.columns.tolist()}")

    # Filter for the specified variable (case-insensitive)
    df_filtered = df[df['CharacteristicName'].str.contains(variable, case=False, na=False)].copy()
    if df_filtered.empty:
        print(f"No records found for variable: {variable}")
        return

    # Convert dates and measured values to appropriate types
    df_filtered['ActivityStartDate'] = pd.to_datetime(df_filtered['ActivityStartDate'], errors='coerce')
    df_filtered = df_filtered.dropna(subset=['ActivityStartDate'])

    df_filtered['ResultMeasureValue'] = pd.to_numeric(df_filtered['ResultMeasureValue'], errors='coerce')
    df_filtered = df_filtered.dropna(subset=['ResultMeasureValue'])

    # Create a 'Month' column to aggregate by month
    df_filtered['Month'] = df_filtered['ActivityStartDate'].dt.to_period('M')
    df_monthly = df_filtered.groupby(['MonitoringLocationIdentifier', 'Month'])['ResultMeasureValue'].mean().reset_index()
    df_monthly['Month'] = df_monthly['Month'].dt.to_timestamp()

    # Determine the measurement unit (if unique across the filtered data)
    unique_units = df_filtered['ResultMeasure/MeasureUnitCode'].unique()
    unit_label = f" ({unique_units[0]})" if len(unique_units) == 1 else ""

    # Set up the plot
    plt.figure(figsize=(12, 8))
    sites = df_monthly['MonitoringLocationIdentifier'].unique()
    for site in sites:
        site_data = df_monthly[df_monthly['MonitoringLocationIdentifier'] == site].copy()
        site_data.sort_values('Month', inplace=True)
        plt.plot(site_data['Month'], site_data['ResultMeasureValue'],
                 marker='o', linestyle='-', label=site)

    plt.xlabel("Month")
    plt.ylabel(f"Measured Value{unit_label}")
    plt.title(f"Monthly Average {variable} Over Time Across Sites")
    plt.legend(title="Site", bbox_to_anchor=(1.05, 1), loc="upper left")
    plt.tight_layout()
    plt.show()

if __name__ == "__main__":
    # Updated path to your CSV file in Google Drive
    csv_path = '/content/drive/My Drive/Colab Notebooks/narrowresult.csv'

    # Prompt the user to enter one or more variables separated by commas
    user_input = input("Enter the variable(s) you want to plot over time (e.g., 'pH, Magnesium'): ")
    variables = [var.strip() for var in user_input.split(",") if var.strip()]

    # Generate a plot for each requested variable
    for variable in variables:
        print(f"\nPlotting for {variable}...")
        plot_variable_over_time(csv_path, variable)
~~~

Figure 3: Code used to generate line plots from narrowresult.csv 

<img width="468" alt="image" src="https://github.com/user-attachments/assets/a1a5ee0c-c83d-4796-bf46-5c287e124bfa" />

Figure 4: Line plot for E. Coli created in part 2 of the lab

~~~ cpp

streamlit.title("Contaminant Explorer App")

streamlit.markdown("""
This app allows you to upload two databases:
- **Station Database:** Contains station locations (e.g. *MonitoringLocationName*, *LatitudeMeasure*, *LongitudeMeasure*).
- **Test Results Database:** Contains water quality test results (e.g. *CharacteristicName*, *ResultMeasureValue*, *ActivityStartDate*, *MonitoringLocationIdentifier*).

Once uploaded, select the contaminant, specify the range of measurement values and dates, and view:
- A map with stations having measurements within the selected range.
- A trend over time (monthly averages) for that contaminant.
""")

streamlit.sidebar.header("1. Upload Databases")
station_file = streamlit.sidebar.file_uploader("Upload Station Database (CSV)", type="csv")
results_file = streamlit.sidebar.file_uploader("Upload Test Results Database (CSV)", type="csv")

if station_file is not None and results_file is not None:
    try:
        station_df = pandas.read_csv(station_file)
        results_df = pandas.read_csv(results_file)
    except Exception as e:
        streamlit.error(f"Error reading files: {e}")
        streamlit.stop()

    # Ensure latitude and longitude are numeric and drop rows with missing coordinates
    if "LatitudeMeasure" in station_df.columns and "LongitudeMeasure" in station_df.columns:
        station_df["LatitudeMeasure"] = pandas.to_numeric(station_df["LatitudeMeasure"], errors="coerce")
        station_df["LongitudeMeasure"] = pandas.to_numeric(station_df["LongitudeMeasure"], errors="coerce")
        station_df = station_df.dropna(subset=["LatitudeMeasure", "LongitudeMeasure"])
    else:
        streamlit.error("Station database must include 'LatitudeMeasure' and 'LongitudeMeasure'.")
        streamlit.stop()

    # Ensure station identifier exists
    if "MonitoringLocationIdentifier" not in station_df.columns:
        # If not present, use "MonitoringLocationName" as the identifier
        if "MonitoringLocationName" in station_df.columns:
            station_df["MonitoringLocationIdentifier"] = station_df["MonitoringLocationName"].astype(str)
        else:
            streamlit.error("Station database must contain 'MonitoringLocationIdentifier' or 'MonitoringLocationName'.")
            streamlit.stop()
    else:
        station_df["MonitoringLocationIdentifier"] = station_df["MonitoringLocationIdentifier"].astype(str)

    # Convert ActivityStartDate to datetime in results_df
    if 'ActivityStartDate' in results_df.columns:
        results_df['ActivityStartDate'] = pd.to_datetime(results_df['ActivityStartDate'], errors='coerce')
    else:
        streamlit.error("Test results database must contain 'ActivityStartDate'.")
        streamlit.stop()

    # Ensure test results have a station identifier column
    if "MonitoringLocationIdentifier" not in results_df.columns:
        streamlit.error("Test results database must contain 'MonitoringLocationIdentifier'.")
        st.stop()
    else:
        results_df["MonitoringLocationIdentifier"] = results_df["MonitoringLocationIdentifier"].astype(str)

    streamlit.sidebar.header("2. Select Contaminant and Filters")
    if "CharacteristicName" not in results_df.columns:
        streamlit.error("Test results database must contain 'CharacteristicName'.")
        streamlit.stop()
    unique_contaminants = sorted(results_df["CharacteristicName"].dropna().unique())
    contaminant = streamlit.sidebar.selectbox("Select Contaminant", unique_contaminants)

    # Filter test results for the selected contaminant (case-insensitive)
    filtered_results = results_df[results_df["CharacteristicName"].str.contains(contaminant, case=False, na=False)].copy()

    if "ResultMeasureValue" not in filtered_results.columns:
        streamlit.error("Test results database must contain 'ResultMeasureValue'.")
        streamlit.stop()
    filtered_results["ResultMeasureValue"] = pandas.to_numeric(filtered_results["ResultMeasureValue"], errors="coerce")
    filtered_results = filtered_results.dropna(subset=["ResultMeasureValue"])

    # Set up measurement range slider
    if not filtered_results.empty:
        min_val = float(filtered_results["ResultMeasureValue"].min())
        max_val = float(filtered_results["ResultMeasureValue"].max())
    else:
        min_val, max_val = 0, 1

    meas_range = streamlit.sidebar.slider("Select Measurement Range", min_value=min_val, max_value=max_val, 
                                    value=(min_val, max_val))

    # Set up date range filter
    filtered_results = filtered_results.dropna(subset=["ActivityStartDate"])
    if not filtered_results.empty:
        min_date = filtered_results["ActivityStartDate"].min().date()
        max_date = filtered_results["ActivityStartDate"].max().date()
    else:
        min_date = datetime.date.today()
        max_date = datetime.date.today()
    date_range = streamlit.sidebar.date_input("Select Date Range", value=(min_date, max_date))

    filtered_results = filtered_results[
        (filtered_results["ResultMeasureValue"] >= meas_range[0]) &
        (filtered_results["ResultMeasureValue"] <= meas_range[1]) &
        (filtered_results["ActivityStartDate"].between(pandas.to_datetime(date_range[0]), pandas.to_datetime(date_range[1])))
    ]

    # Get selected station identifiers from filtered test results
    selected_stations = filtered_results["MonitoringLocationIdentifier"].unique()
    streamlit.write("Selected Station Identifiers:", selected_stations)

    # Filter station database based on selected station identifiers
    station_subset = station_df[station_df["MonitoringLocationIdentifier"].isin(selected_stations)]
    streamlit.write("Station Subset for Map:", station_subset)

    streamlit.header("Map of Stations with Selected Contaminant")
    if not station_subset.empty:
        avg_lat = station_subset["LatitudeMeasure"].mean()
        avg_lon = station_subset["LongitudeMeasure"].mean()
        m = folium.Map(location=[avg_lat, avg_lon], zoom_start=8)
        for _, row in station_subset.iterrows():
            folium.Marker(
                location=[row["LatitudeMeasure"], row["LongitudeMeasure"]],
                popup=row["MonitoringLocationIdentifier"]
            ).add_to(m)
        streamlit_folium(m, width=700, height=500)
    else:
        streamlit.write("No stations found for the selected criteria.")

    streamlit.header(f"Trend Over Time for {contaminant}")
    if not filtered_results.empty:
        filtered_results["Month"] = filtered_results["ActivityStartDate"].dt.to_period("M")
        trend_df = filtered_results.groupby(["MonitoringLocationIdentifier", "Month"])["ResultMeasureValue"].mean().reset_index()
        trend_df["Month"] = trend_df["Month"].dt.to_timestamp()
        matplotlib.figure(figsize=(12, 8))
        for station in trend_df["MonitoringLocationIdentifier"].unique():
            station_data = trend_df[trend_df["MonitoringLocationIdentifier"] == station].sort_values("Month")
            matplotlib.plot(station_data["Month"], station_data["ResultMeasureValue"], marker="o", linestyle="-", label=station)
        matplotlib.xlabel("Time")
        matplotlib.ylabel("Measurement Value")
        matplotlib.title(f"Trend of {contaminant} Over Time")
        matplotlib.legend(title="Station", bbox_to_anchor=(1.05, 1), loc="upper left")
        streamlit.pyplot(matplotlib)
    else:
        streamlit.write("No measurements found for the selected criteria.")

else:
    streamlit.write("Please upload both the station and test results databases.")

~~~

Figure 5: Code used to generate water contaminant streamlit app

<img width="468" alt="image" src="https://github.com/user-attachments/assets/9714326c-6d75-4740-a8f7-08385fba2656" />

Figure 6: Water Contaminant App

Github Repository: https://github.com/jwmi239/Lab-10-App

App: https://supercoolwaterqualityapp.streamlit.app/



## Discussion

LLM AI capabilities are continually growing and recognized in today’s modern technological landscape. As future professionals, it is important to recognize the technologies that will likely play a role in our careers. Understanding how to use Ai allows users greater access to writing and working with code – the primary basis on which we develop and run digital environments. In completing this lab, Ai proved an effective tool in writing Python and integrating given resources to complete the desired tasks. Throughout this process, two conclusions were drawn regarding the most fruitful use of AI. 

First, some knowledge of code is beneficial. While it is possible to feed back to the AI when the code does not work as intended over and over until it gives the wanted outcome, this can be tedious and time consuming. Understanding the AI code allows users to make their own modifications as needed to fit the code to their desired outcomes. The AI may also give generic functions that need to be specified to work within the user’s code, an example being paths. Knowledge of code allows the user to facilitate the code generation process while still allowing the AI to generate the bulk code. The user is able to proofread and specify the code to best meet their needs.

Secondly, how questions are asked to the model directly impacts the outcomes of the model. Understanding how to phrase a question to get the AI to give the desired outcome requires skill from the user. Being clear is important because the AI needs to interpret the given prompt. Therefore, content knowledge regarding desired outcomes can aid in the production of code, as the user can be more specific regarding the desired outcome. Knowledge of code can also be beneficial in this regard, as a user can more easily convey the desired functions or describe errors within the code. Additionally, it was discussed within the lab that proper language also increases the likelihood of the desired outcome, as using proper language best reflects the prompts used to train the AI


## Conclusion

AI has begun revolutionizing how code can be written. Using a complex language model, AI is capable of writing code and creating websites within just a few minutes when given proper prompts. Key to using this AI tool to its greatest potential, users can familiarize themselves with code and coding resources so that they can generate sufficient prompts. These users will also be able to use their coding knowledge to proofread generated code and modify that code to meet their developing needs. AI can assist coding projects in creating countless real world applicable outcomes, including web-based app interfaces.