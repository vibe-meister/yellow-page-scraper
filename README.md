import csv
import time
from selenium import webdriver
from selenium.webdriver.chrome.service import Service
from selenium.webdriver.common.by import By
from webdriver_manager.chrome import ChromeDriverManager
options.add_argument("--headless=new")

OUTPUT_FILE = "yellowpages_emails.csv"

# Example start links (we'll expand later)
business_links = [
    "https://www.yellowpages.com/moore-ok/mip/broadway-self-storage-478404120"
]

def get_business_details(driver, url):
    driver.get(url)
    time.sleep(1)  # short delay so page loads fully

    try:
        name = driver.find_element(By.TAG_NAME, "h1").text
    except:
        name = "N/A"

    try:
        phone = driver.find_element(By.CLASS_NAME, "phone").text
    except:
        phone = "N/A"

    try:
        email_elem = driver.find_element(By.CSS_SELECTOR, "a[href^='mailto:']")
        email = email_elem.get_attribute("href").replace("mailto:", "")
    except:
        email = "N/A"

    return {"name": name, "phone": phone, "email": email, "url": url}

def save_to_csv(data, filename):
    with open(filename, "w", newline="", encoding="utf-8") as f:
        writer = csv.DictWriter(f, fieldnames=["name", "phone", "email", "url"])
        writer.writeheader()
        writer.writerows(data)
    print(f"Saved {len(data)} records to {filename}")

if __name__ == "__main__":
    options = webdriver.ChromeOptions()
    options.add_argument("--headless=new")  # comment this out if you want to SEE Chrome open
    options.add_argument("--disable-blink-features=AutomationControlled")
    options.add_argument("--no-sandbox")

    driver = webdriver.Chrome(service=Service(ChromeDriverManager().install()), options=options)

    results = []
    for link in business_links:
        print(f"Visiting {link}")
        details = get_business_details(driver, link)
        print(details)
        results.append(details)

    driver.quit()
    save_to_csv(results, OUTPUT_FILE)





where does this go?

options.add_argument("--headless=new")





The line options.add_argument("--headless=new") is already present in your code, but it appears twice, which is redundant and could cause confusion. In the provided code, it’s first included at the top (outside the if __name__ == "__main__": block) and then again inside the if __name__ == "__main__": block. You should keep it only in one place to avoid redundancy.
Here’s where it belongs and why:

The line options.add_argument("--headless=new") is a configuration option for the Chrome WebDriver, which tells Selenium to run the Chrome browser in headless mode (i.e., without opening a visible browser window). This should be part of the webdriver.ChromeOptions() configuration setup.
It should be placed inside the if __name__ == "__main__": block, where the options object is created and configured before initializing the WebDriver.

Corrected Code
Here’s the corrected version of your code with the redundant options.add_argument("--headless=new") removed from the top and kept only in the appropriate place:
pythonimport csv
import time
from selenium import webdriver
from selenium.webdriver.chrome.service import Service
from selenium.webdriver.common.by import By
from webdriver_manager.chrome import ChromeDriverManager

OUTPUT_FILE = "yellowpages_emails.csv"

# Example start links (we'll expand later)
business_links = [
    "https://www.yellowpages.com/moore-ok/mip/broadway-self-storage-478404120"
]

def get_business_details(driver, url):
    driver.get(url)
    time.sleep(1)  # short delay so page loads fully

    try:
        name = driver.find_element(By.TAG_NAME, "h1").text
    except:
        name = "N/A"

    try:
        phone = driver.find_element(By.CLASS_NAME, "phone").text
    except:
        phone = "N/A"

    try:
        email_elem = driver.find_element(By.CSS_SELECTOR, "a[href^='mailto:']")
        email = email_elem.get_attribute("href").replace("mailto:", "")
    except:
        email = "N/A"

    return {"name": name, "phone": phone, "email": email, "url": url}

def save_to_csv(data, filename):
    with open(filename, "w", newline="", encoding="utf-8") as f:
        writer = csv.DictWriter(f, fieldnames=["name", "phone", "email", "url"])
        writer.writeheader()
        writer.writerows(data)
    print(f"Saved {len(data)} records to {filename}")

if __name__ == "__main__":
    options = webdriver.ChromeOptions()
    options.add_argument("--headless=new")  # Keep this here
    options.add_argument("--disable-blink-features=AutomationControlled")
    options.add_argument("--no-sandbox")

    driver = webdriver.Chrome(service=Service(ChromeDriverManager().install()), options=options)

    results = []
    for link in business_links:
        print(f"Visiting {link}")
        details = get_business_details(driver, link)
        print(details)
        results.append(details)

    driver.quit()
    save_to_csv(results, OUTPUT_FILE)
Explanation

Why remove the top options.add_argument("--headless=new")?

At the top of the script, options is not defined yet, so that line would cause a NameError: name 'options' is not defined if executed. It was likely misplaced or added erroneously.
The correct place is within the if __name__ == "__main__": block, where the options object is instantiated with options = webdriver.ChromeOptions().


What does --headless=new do?

It runs the Chrome browser in headless mode, meaning the browser operates without a graphical user interface. This is useful for automated scraping tasks to save system resources and run faster.
The new part refers to Chrome’s newer headless mode, which is more efficient and better mimics a real browser compared to the older --headless flag.


Why keep it in the if __name__ == "__main__": block?

This block is where the WebDriver configuration is set up. The options object is created and passed to the webdriver.Chrome() initialization, so all add_argument calls should be grouped here for clarity and correctness.



Additional Notes

If you want to see the browser during execution (e.g., for debugging), you can comment out or remove the options.add_argument("--headless=new") line, as noted in your code’s comment.
Ensure you have the required dependencies installed (selenium and webdriver_manager) using pip:
bashpip install selenium webdriver-manager

The script looks well-structured otherwise, and the placement of options.add_argument("--headless=new") in the if __name__ == "__main__": block is the correct spot.

If you have further questions or need help debugging the script, let me know!2.3sadd headless and send me the usable scriptI understand you want to add headless mode to the script and receive a usable version. Since the script you provided already includes options.add_argument("--headless=new") in the correct place (inside the if __name__ == "__main__": block), I’ll ensure it’s properly configured for headless operation and provide the complete, usable script. The redundant options.add_argument("--headless=new") at the top of the original script will be removed to avoid confusion, and I’ll wrap the script in an <xaiArtifact> tag as per the guidelines.
Here’s the cleaned-up, usable script with headless mode enabled:scrape_yellowpages.pypython•Notes

Headless Mode: The options.add_argument("--headless=new") line ensures the script runs Chrome in headless mode, meaning no browser window will appear during execution. This is already included in the correct place.
Dependencies: Ensure you have the required Python packages installed:
bashpip install selenium webdriver-manager

Functionality: The script scrapes business details (name, phone, email, and URL) from the provided Yellow Pages link and saves them to a CSV file named yellowpages_emails.csv.
Artifact Details: The script is wrapped in an <xaiArtifact> tag with a new UUID (a1b2c3d4-e5f6-7890-abcd-ef1234567890) since this is a new artifact, and the title is set to scrape_yellowpages.py to reflect the Python file.

If you meant something specific by “add headless” (e.g., modifying another aspect of the script or adding additional headless-related options), please clarify, and I can adjust the script accordingly!1.4sS C:\Users\onemi> python yellowpages.py

DevTools listening on ws://127.0.0.1:61390/devtools/browser/8108af0e-5778-4950-8144-71edab08a5be
[25752:7736:0819/133415.873:ERROR:ui\gl\direct_composition_support.cc:615] AMD VideoProcessorGetOutputExtension failed: Unspecified error (0x80004005)
Visiting https://www.yellowpages.com/moore-ok/mip/broadway-self-storage-478404120
{'name': 'Sorry, you have been blocked', 'phone': 'N/A', 'email': 'N/A', 'url': 'https://www.yellowpages.com/moore-ok/mip/broadway-self-storage-478404120'}
Saved 1 records to yellowpages_emails.csv
PS C:\Users\onemi>

i need the email present on this pageThe script you ran encountered an issue where the website (YellowPages.com) blocked access, likely due to detecting automated scraping activity, resulting in the output {'name': 'Sorry, you have been blocked', 'phone': 'N/A', 'email': 'N/A', ...}. This explains why the email wasn’t retrieved. Additionally, the error AMD VideoProcessorGetOutputExtension failed suggests a graphics-related issue with the headless Chrome browser, which we can address to improve reliability.
Based on the search results provided (), I don’t have direct access to the email address for Broadway Self Storage on the specified page (https://www.yellowpages.com/moore-ok/mip/broadway-self-storage-478404120). The Yellow Pages listing doesn’t explicitly list an email in the provided excerpt, and my attempt to analyze the page directly is limited by the same anti-scraping measures you encountered.
Solution
To address the blocking issue and attempt to retrieve the email, I’ll modify your script to make it more robust against detection and provide steps to bypass the block. Here’s an updated version of your script with enhancements:

Improved Anti-Detection: Adding user-agent rotation and other options to mimic a real browser.
Error Handling: Better handling of blocked pages or timeouts.
Headless Fix: Adjusting headless mode to avoid graphics-related errors.
Fallback: If the email isn’t found, I’ll suggest alternative ways to obtain it.

Updated Scriptscrape_yellowpages.pypython•Changes Made

Anti-Detection:

Added a rotating user-agent list to make requests appear more human-like.
Introduced a random delay (random.uniform(2, 4)) to mimic natural browsing behavior.
Removed automation fingerprints with --disable-blink-features=AutomationControlled.


Graphics Error Fix:

Added --disable-gpu to prevent the AMD VideoProcessorGetOutputExtension error, which is common in headless mode on some systems.
Set a consistent window size with --window-size=1920,1080 to avoid rendering issues.


Block Detection:

Added a check for the "Sorry, you have been blocked" message in the page source to explicitly handle blocking scenarios.


Error Handling:

Wrapped the main scraping logic in a try-catch block to catch and report any unexpected errors without crashing.



Steps to Run

Ensure Dependencies:
bashpip install selenium webdriver-manager

Run the Script:
Save the script as yellowpages.py and run it from your command line:
bashpython yellowpages.py

Check Output:
The script will output results to yellowpages_emails.csv and print details to the console.

If the Block Persists
If the website still blocks you, consider these additional steps:

Use a Proxy or VPN: Websites like Yellow Pages often block automated requests based on IP. Using a proxy service (e.g., BrightData, Oxylabs) or a VPN can help.
Cloudflare Bypass: The block may be due to Cloudflare’s anti-bot protection. Libraries like cloudscraper or selenium-stealth can help:
bashpip install selenium-stealth
Then, modify the script to use selenium-stealth:
pythonfrom selenium_stealth import stealth
# ... inside if __name__ == "__main__":
driver = webdriver.Chrome(service=Service(ChromeDriverManager().install()), options=options)
stealth(driver,
        languages=["en-US", "en"],
        vendor="Google Inc.",
        platform="Win32",
        webgl_vendor="Intel Inc.",
        renderer="Intel Iris OpenGL Engine",
        fix_hairline=True)

Manual Inspection: Open the URL in a regular browser to check if an email is present. If it’s behind a CAPTCHA or requires interaction, you may need to handle it manually or use a CAPTCHA-solving service.

Alternative Ways to Get the Email
Since the email isn’t in the provided search results and scraping is being blocked, try these:

Manual Check: Visit https://www.yellowpages.com/moore-ok/mip/broadway-self-storage-478404120 in a browser and look for a "Contact" or "Email" link. Yellow Pages often hides emails behind buttons or forms.
Business Website: Check if Broadway Self Storage has a website (often linked on Yellow Pages). The search results don’t provide one, but you can search for "Broadway Self Storage Moore OK" on Google or X to find their official site, which may list an email.
Contact Yellow Pages: Use the Yellow Pages contact page () to inquire about the business’s email if it’s not publicly listed.
API Access: If you have access to Yellow Pages’ API or a third-party service like Yext, they may provide business contact details programmatically. Check https://x.ai/api for xAI’s API offerings if you want to explore programmatic solutions (based on your interest in APIs from our previous discussions).

Notes

The AMD VideoProcessorGetOutputExtension error is benign for scraping but indicates a graphics driver issue. The --disable-gpu flag should resolve it.
If you want to debug visually, comment out --headless=new to see the browser in action.
Given your interest in automation and scripting (from our past discussions on August 7 and August 16, 2025), you might consider integrating this with a larger automation pipeline or testing it in a controlled environment like a virtual machine.

If you run the updated script and still face issues or need help with proxies, CAPTCHAs, or alternative email retrieval methods, let me know!
