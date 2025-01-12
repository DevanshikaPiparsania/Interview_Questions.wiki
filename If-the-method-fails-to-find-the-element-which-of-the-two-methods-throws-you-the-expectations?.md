In Selenium, when an element is not found, the type of exception thrown depends on the method used to locate the element. Here's how it works:

1. Single Element Locator (e.g., find_element)
Method: find_element(By.<locator>, "value")
Behavior: If the element is not found, it throws a NoSuchElementException immediately.
Example:
`from selenium.common.exceptions import NoSuchElementException

try:
    driver.find_element(By.ID, "non_existent_id")
except NoSuchElementException:
    print("Element not found!")
`
2. Multiple Elements Locator (e.g., find_elements)
Method: find_elements(By.<locator>, "value")
Behavior: If the element is not found, it does not throw an exception. Instead, it returns an empty list ([]).
`elements = driver.find_elements(By.ID, "non_existent_id")
if not elements:
    print("No elements found!")
`
<html>
<body>
<!--StartFragment--><h3><strong>Comparison</strong>:</h3>
Method------ | Throws Exception-------------| Returns---------------------------------

-------------| -----------------------------| --------------------------

find_element | Yes (NoSuchElementException).| The first matching element

find_elements| No...........................| An empty list if no elements are found


<!--EndFragment-->
</body>
</html>

### Recommendation:
* Use find_element when you expect exactly one element and want an exception if it's missing.
* Use find_elements when:
* You expect zero or more matching elements.
* You're okay with handling the scenario where no elements are found via an empty list.