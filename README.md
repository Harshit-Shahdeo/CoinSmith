Crypto Price Tracker

A responsive cryptocurrency price tracking web application built using React and Tailwind CSS. The application provides real-time market data, detailed cryptocurrency insights, and interactive price trend visualizations by integrating the CoinGecko API and Google Charts.

Features

Displays the top 10 cryptocurrencies with current prices and 24-hour percentage changes

Search functionality for retrieving data of any cryptocurrency supported by CoinGecko

Dedicated pages for individual cryptocurrencies with detailed market information

Interactive historical price charts rendered using Google Charts

Fully responsive user interface styled with Tailwind CSS

Technologies Used

React

Tailwind CSS

CoinGecko API

Google Charts

React Router

Installation and Setup

Clone the repository and run the application locally using the following commands:

git clone https://github.com/Harshit-Shahdeo/crypto-price-tracker.git
cd crypto-price-tracker
npm install
npm start


The application will be available at:

http://localhost:3000

Application Workflow

Real-time cryptocurrency data is fetched from the CoinGecko REST API

React hooks (useState, useEffect) are used for state and data management

Client-side routing is implemented using React Router

URL parameters are used to fetch and display data for individual cryptocurrencies

Historical market data is processed and visualized through Google Charts.
