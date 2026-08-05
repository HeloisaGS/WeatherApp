# 🌦️ Challenge - Weather App

This repository contains the solution developed for the Weather App technical challenge.

The application is an Android weather app that uses the [OpenWeather API](https://openweathermap.org/api) to retrieve and display weather information from different locations using predefined coordinates.

The implemented weather data includes:

- 🌡️ Temperature
- 💧 Humidity
- 🌬️ Atmospheric pressure
---

## 🚧 Implemented Features

During the development of this challenge, the following features and fixes were implemented:

- [x] 🔑 API Key configuration through the `local.properties` file
- [x] 📊 Fetching and displaying atmospheric pressure data from the API
- [x] 🔄 Data refresh functionality through the Refresh button
- [x] 🎨 Fixed weather icons rendering
- [x] 🧹 Removed duplicate weather data entries
---

## 🛠️ Technologies Used

- Java
- Android SDK
- Android Architecture Components (ViewModel and LiveData)
- Retrofit/OkHttp for API communication
- OpenWeather API
- Gradle
- Material Components
---


## 🧠 Technical Decisions and Improvements

- Separated responsibilities between ViewModel and Repository to organize data fetching logic.
- Implemented location handling to prevent duplicated weather information.
- Integrated the OpenWeather API using the predefined coordinates provided by the challenge.