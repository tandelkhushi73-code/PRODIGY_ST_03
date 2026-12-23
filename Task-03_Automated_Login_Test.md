# Task-03: Automated Login Test for a Web Application

**Website Tested:** https://www.saucedemo.com/

## 1. Test Cases

Both positive and negative test cases were checked on the login page:

| Test ID | Test Type | What Was Checked | Login Details Used | Expected Result | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| TC_01 | Positive | Login with right username and password | User: `standard_user`<br>Pass: `secret_sauce` | User logs in and opens the products page. | PASS |
| TC_02 | Negative | Login with wrong password | User: `standard_user`<br>Pass: `wrong_pass123` | Shows error: "Username and password do not match any user in this service" | PASS |
| TC_03 | Negative | Login with wrong username | User: `unknown_user`<br>Pass: `secret_sauce` | Shows error: "Username and password do not match any user in this service" | PASS |
| TC_04 | Negative | Login with both boxes empty | User: `(empty)`<br>Pass: `(empty)` | Shows error: "Epic sadface: Username is required" | PASS |
| TC_05 | Negative | Login with empty password box | User: `standard_user`<br>Pass: `(empty)` | Shows error: "Epic sadface: Password is required" | PASS |
| TC_06 | Negative | Login with a locked account | User: `locked_out_user`<br>Pass: `secret_sauce` | Shows error: "Epic sadface: Sorry, this user has been locked out." | PASS |

## 2. Test Script (`test_login.py`)

Python script using Selenium and Pytest to run all positive and negative login tests:

```python
import pytest
from selenium import webdriver
from selenium.webdriver.common.by import By
import time

URL = "https://www.saucedemo.com/"

@pytest.fixture
def driver():
    browser = webdriver.Chrome()
    browser.maximize_window()
    browser.get(URL)
    yield browser
    browser.quit()

def enter_login_details(driver, username, password):
    driver.find_element(By.ID, "user-name").send_keys(username)
    driver.find_element(By.ID, "password").send_keys(password)
    driver.find_element(By.ID, "login-button").click()
    time.sleep(1)

# Positive Test: Valid Credentials
def test_valid_login(driver):
    enter_login_details(driver, "standard_user", "secret_sauce")
    assert "inventory.html" in driver.current_url

# Negative Test: Invalid Password
def test_invalid_password(driver):
    enter_login_details(driver, "standard_user", "wrong_pass123")
    error_text = driver.find_element(By.CSS_SELECTOR, "h3[data-test='error']").text
    assert "Username and password do not match" in error_text

# Negative Test: Invalid Username
def test_invalid_username(driver):
    enter_login_details(driver, "unknown_user", "secret_sauce")
    error_text = driver.find_element(By.CSS_SELECTOR, "h3[data-test='error']").text
    assert "Username and password do not match" in error_text

# Negative Test: Empty Fields
def test_empty_fields(driver):
    enter_login_details(driver, "", "")
    error_text = driver.find_element(By.CSS_SELECTOR, "h3[data-test='error']").text
    assert "Username is required" in error_text

# Negative Test: Empty Password
def test_empty_password(driver):
    enter_login_details(driver, "standard_user", "")
    error_text = driver.find_element(By.CSS_SELECTOR, "h3[data-test='error']").text
    assert "Password is required" in error_text

# Negative Test: Locked Out User
def test_locked_out_user(driver):
    enter_login_details(driver, "locked_out_user", "secret_sauce")
    error_text = driver.find_element(By.CSS_SELECTOR, "h3[data-test='error']").text
    assert "Sorry, this user has been locked out" in error_text
```
