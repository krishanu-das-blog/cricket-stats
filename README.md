import json
import time
from playwright.sync_api import sync_playwright

BASE_URL = "https://espncricinfo.com"

def scrape_all_pages():
    all_data = []
    headers = []
    page_num = 1

    with sync_playwright() as p:
        # Launch a real Chromium browser so ESPNcricinfo doesn't block it
        browser = p.chromium.launch(headless=True)
        context = browser.new_context(user_agent="Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36")
        page = context.new_page()

        while True:
            url = f"{BASE_URL};page={page_num}"
            print(f"Scraping page {page_num}...")
            page.goto(url, wait_until="domcontentloaded", timeout=60000)
            page.wait_for_selector("table.engineTable", timeout=15000)

            # Extract rows using browser JavaScript
            table_data = page.evaluate("""() => {
                const tables = Array.from(document.querySelectorAll('table.engineTable'));
                const target = tables.find(t => t.innerText.includes('Player') && t.innerText.includes('Mat'));
                if (!target) return null;
                return Array.from(target.querySelectorAll('tr')).map(row => 
                    Array.from(row.querySelectorAll('th, td')).map(c => c.innerText.trim())
                ).filter(r => r.length > 1);
            }""")

            if not table_data or len(table_data) <= 1:
                break

            if page_num == 1:
                headers = table_data

            # Convert rows into clean JSON objects
            for row in table_data[1:]:
                if len(row) == len(headers):
                    all_data.append(dict(zip(headers, row)))

            # Check if a "Next" page button exists
            has_next = page.evaluate("() => document.body.innerText.includes('Next >')")
            if not has_next:
                break

            page_num += 1
            time.sleep(2) # Polite pause between pages

        browser.close()

    with open("stats.json", "w", encoding="utf-8") as f:
        json.dump(all_data, f, indent=2)
    print(f"Saved {len(all_data)} total records to stats.json")

if __name__ == "__main__":
    scrape_all_pages()
