# Web Scraping & Supabase Upload Assignment

## Overview
- **Part 1 (Assignment 3):** Scrape 8 websites with Python (`requests`, `BeautifulSoup`, `pandas`) and save each as a cleaned CSV.
- **Part 2 (Assignment 4):** Upload the 8 CSV files to a Supabase (PostgreSQL) database and verify the record counts.

## Files
- `250200097_G_pradeep_sec_2_ass_3.ipynb`: scraping and CSV creation
- `250200097_G_pradeep_sec_2_ass_4.ipynb`: upload to Supabase

## Tasks and Output Files

| Task | Website | Output CSV | Supabase Table |
|------|---------|------------|----------------|
| 1 | CarDekho used cars | `cardekho_used_cars.csv` | `used_cars` |
| 2 | JustWatches | `justwatches_data.csv` | `watches` |
| 3 | Flipkart smart TVs | `flipkart_smart_tvs.csv` | `smart_tvs` |
| 4 | OYO hotels, Chennai | `oyo_hotels_chennai.csv` | `oyo_hotels` |
| 5 | Bike hire, Chennai | `bike_hire_chennai.csv` | `bike_rentals` |
| 6 | Flipkart 5G mobiles | `flipkart_5g_mobiles.csv` | `mobiles_5g` |
| 7 | Second Hand Bazaar furniture | `furniture_listings.csv` | `furniture_listings` |
| 8 | Flipkart books | `flipkart_books.csv` | `books` |

## How to Run
1. Open both notebooks in **Google Colab**.
2. Run `250200097_G_pradeep_sec_2_ass_3.ipynb` from top to bottom to get the 8 CSV files.
3. Run `250200097_G_pradeep_sec_2_ass_4.ipynb` and upload the 8 CSV files when asked.
4. Enter your Supabase details when prompted:
   - **Host:** Session pooler host (`aws-1-<region>.pooler.supabase.com`)
   - **Database:** `postgres`
   - **Port:** `5432`
   - **User:** `postgres.<your-project-ref>`
   - **Password:** your database password
5. Check that every table shows **PASS**, then view the data in Supabase's Table Editor.
