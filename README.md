# SecondPythonAutomation
I have recently completed my python course and since i know selenium earlier i used a normal check in checkout process in "https://www.saucedemo.com/" so mentioned practice site and wanted to display my code and my findings here

# Code starts here
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.common.keys import Keys
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

driver = webdriver.Chrome()
driver.get("https://www.saucedemo.com/")
driver.maximize_window()
wait = WebDriverWait(driver, 10)

# Login
username = wait.until(EC.presence_of_element_located((By.ID, "user-name")))
password = wait.until(EC.presence_of_element_located((By.ID, "password")))
username.send_keys("standard_user")
password.send_keys("secret_sauce")

login_button = wait.until(EC.element_to_be_clickable((By.ID, "login-button")))
login_button.click()

# Select a product
product = wait.until(EC.element_to_be_clickable((By.XPATH, "//div[text()='Sauce Labs Backpack']")))
product.click()

# Add to cart
add_to_cart = wait.until(EC.element_to_be_clickable((By.ID, "add-to-cart-sauce-labs-backpack")))
add_to_cart.click()

# Go to cart
cart = wait.until(EC.element_to_be_clickable((By.CLASS_NAME, "shopping_cart_link")))
cart.click()

# Checkout
checkout = wait.until(EC.element_to_be_clickable((By.ID, "checkout")))
checkout.click()

# Fill checkout info
first_name = wait.until(EC.presence_of_element_located((By.ID, "first-name")))
last_name = wait.until(EC.presence_of_element_located((By.ID, "last-name")))
postal_code = wait.until(EC.presence_of_element_located((By.ID, "postal-code")))
first_name.send_keys("John")
last_name.send_keys("Doe")
postal_code.send_keys("12345")

continue_button = wait.until(EC.element_to_be_clickable((By.ID, "continue")))
continue_button.click()

# Finish order
finish = wait.until(EC.element_to_be_clickable((By.ID, "finish")))
finish.click()

print("✅ Order completed successfully!")

driver.quit()

