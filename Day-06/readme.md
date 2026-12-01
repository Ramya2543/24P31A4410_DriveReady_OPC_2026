# Sweet Crumbs AI Agent — RAG, Tools & Order Management

## Overview

Sweet Crumbs AI Agent is an intelligent customer-support and cake-ordering assistant built for a home bakery. It uses an LLM, LangGraph, tools, ChromaDB and Google Sheets to answer customer FAQs, provide cake prices, manage orders and handle general customer messages.

This project is part of the **12-Day Agentic AI Workshop – Drive Ready | OPC Initiative**.

## Features

- **Intent Classification:** Classifies customer messages into order, FAQ or other categories.
- **FAQ Support with RAG:** Uses ChromaDB to retrieve relevant bakery policies and information.
- **Price Calculation:** Calculates cake prices based on menu items and quantities.
- **Order Management:** Collects customer details, cake selection, quantity, pickup date and eggless preference.
- **Google Sheets Integration:** Stores customer order details in Google Sheets.
- **Agentic Workflow:** Uses LangGraph to route messages to the appropriate agent.
- **Customer Assistance:** Handles greetings and general bakery-related queries.

## Technologies Used

- Python
- LangChain
- LangGraph
- Groq LLM
- ChromaDB
- Google Colab
- Google Sheets
- gspread
- Pydantic

## Architecture

1. Customer sends a message.
2. The LLM classifies the message into an intent.
3. LangGraph routes the message:
   - **FAQ:** Answers questions using FAQ retrieval, price and opening-hours tools.
   - **Order:** Collects order information, calculates totals and records orders.
   - **Other:** Responds to greetings and unrelated messages.
4. ChromaDB retrieves relevant bakery information when required.
5. Google Sheets is used to store order records.

## Knowledge Base

The FAQ knowledge base contains information about:

- Delivery charges and delivery distance
- Payment methods and advance payments
- Cancellation policies
- Custom and photo cakes
- Advance notice for orders
- Eggless cakes
- Allergens
- Cake storage
- Cake messages
- Candles
- Bulk-order discounts
- Pickup and opening hours

## Sample Menu

| Item | Price |
|---|---:|
| Plum Cake | ₹500 |
| Chocolate Cake | ₹650 |
| Cupcake | ₹80 |

## Sample Customer Queries

- Do you deliver to my area?
- I'm Ravi, book 2 eggless plum cakes for 24 Dec.
- Good morning!
- Is the plum cake nut-free?

## Setup

1. Open the notebook in Google Colab.
2. Install the required Python libraries.
3. Add your `GROQ_API_KEY` to Google Colab Secrets.
4. Authenticate your Google account for Google Sheets access.
5. Run the notebook cells in order.
6. Initialize the ChromaDB FAQ collection.
7. Connect or create the Google Sheets order spreadsheet.
8. Test the agent using sample customer queries.

## Project Structure

```text
Sweet-Crumbs-AI-Agent/
│
└── Untitled1.ipynb
```

## Learning Outcomes

- Understanding agentic AI workflows
- Structured LLM outputs and intent classification
- Building workflows with LangGraph
- Tool calling with LangChain
- Retrieval-Augmented Generation (RAG)
- Vector database integration with ChromaDB
- Google Sheets API integration
- Building practical AI agents for business automation

## Workshop

**Drive Ready – AI Agents | One Person Company (OPC) Initiative**

## Author

RamyaSri Chakka
