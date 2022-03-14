import asyncio
from pyppeteer import launch
from time import sleep

async def main():
    #browser = await launch(headless = False, executablePath = r"C:\Program Files (x86)\Google\Chrome\Application\chrome.exe")
    browser = await launch(headless = False, executablePath = r"C:\Program Files\Mozilla Firefox\firefox.exe") #, executablePath = r"C:\Program Files\Mozilla Firefox\firefox.exe"  , executablePath = r"C:\Program Files (x86)\Google\Chrome\Application\chrome.exe"
    page = await browser.newPage()
    sleep(5)
    await page.goto('https://store.mafagafo.com/store', waitUntil = 'networkidle0', timeout= 0)
    print('Passou')
    sleep(2)
    sellbtn = await page.waitForXPath('//*[@id="__next"]/div[3]/div[2]/button[1]')
    await sellbtn.click()
    sleep(100)
    await browser.close()

asyncio.get_event_loop().run_until_complete(main())