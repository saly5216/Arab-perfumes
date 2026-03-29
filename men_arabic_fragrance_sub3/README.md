# Boutiqaat Men's Arabic Fragrances Scraper Pipeline - Group 3

Automated web scraping pipeline for Boutiqaat men's arabic fragrance products (Group 3) with S3 storage and Excel report generation.

## Features

✅ **Automated Web Scraping**
- Scrapes men's arabic fragrance subcategories from boutiqaat.com
- Extracts detailed product information (name, price, brand, description, ratings, etc.)
- Handles infinite scroll pagination automatically

✅ **Image Management**
- Downloads product images from the website
- Uploads to AWS S3 with organized folder structure
- Generates S3 paths for reference in Excel files

✅ **Excel Report Generation**
- Creates one Excel file per category
- Separate worksheet for each subcategory
- Includes summary statistics
- Professional formatting with colors and borders
- S3 image path column for easy reference

✅ **S3 Storage with Date Partitioning**
- Organized folder structure: `bucket/boutiqaat-data/year=YYYY/month=MM/day=DD/men/arabic-fragrance/`
- Separate folders for images and Excel files
- Easy to query and organize data by date

## Scraped Categories - Group 3

This pipeline scrapes the following men's arabic fragrance subcategories:
1. All Over Spray
2. Scented Powder
3. Oriental Perfume Gift Sets

## Running the Scraper

From the project root directory:
```bash
python -m men_arabic_fragrance_sub3.main
```

## Output

### Excel Files
- Location: S3 → `boutiqaat-data/year=YYYY/month=MM/day=DD/men/arabic-fragrance/excel-files/`
- Format: `{category_name}_{timestamp}.xlsx`

### Images
- Location: S3 → `boutiqaat-data/year=YYYY/month=MM/day=DD/men/arabic-fragrance/images/{category}/`
- Format: `{sku}_image.jpg`

## Automated Scheduling

This pipeline runs automatically via GitHub Actions daily at **12:00 AM UTC**.

## Async Processing

The pipeline processes up to 3 subcategories concurrently using asyncio with a semaphore to prevent overwhelming the server.
