# sprint_6.1
Финальный проект (спринт 6) - тестирование сервиса Яндекс_Самокат
Для тестирования бысоздания автотестов использовалось Page Object Model, был создан allure-отчёт
При попытке запушить изменения, после первой правки, возникла ошибка, которую не удалось исправить.  
Для проекта создан новый репозиторий.
Комментарии по первому варианту:

@DolgoarshinnykhLG commented on this pull request.

In locators.py:

> +    INCORRECT_FIRST_NAME_MESSAGE = [By.XPATH, ".//input[contains(@placeholder,'Имя')]/parent::div/div"]
+    LAST_NAME_INPUT = [By.XPATH, ".//input[contains(@placeholder,'Фамилия')]"]
+    INCORRECT_LAST_NAME_MESSAGE = [By.XPATH, ".//input[contains(@placeholder,'Фамилия')]/parent::div/div"]
+    ADDRESS_INPUT = [By.XPATH, ".//input[contains(@placeholder,'Адрес')]"]
+    INCORRECT_ADDRESS_MESSAGE = [By.XPATH, ".//input[contains(@placeholder,'Адрес')]/parent::div/div"]
+    SUBWAY_FIELD = [By.XPATH, ".//input[contains(@placeholder,'метро')]"]  # /parent::div
+    INCORRECT_SUBWAY_MESSAGE = [By.XPATH, ".//input[contains(@placeholder,'метро')]/parent::div/parent::div/parent::div/div[@class!='select-search']"]
Можно лучше: локаторы получились хрупковаты. Можно сделать их стабильнее, если привязываться к уникальным атрибутам искомого элемента

In pages/base_page.py:

> +    StaleElementReferenceException,
+)
+from utils.urls import Urls
+
+
+class BasePage:
+    """Базовый объект страницы: удобные ожидания, скролл и безопасные клики."""
+
+    def __init__(self, driver):
+        self.driver = driver
+
+    # ---------- базовые ожидания ----------
+    def _wait(self, timeout: int = 10) -> WebDriverWait:
+        return WebDriverWait(self.driver, timeout)
+
+    def find_element(self, locator, timeout: int = 10):
Необходимо исправить здесь и далее: не хватает аннотации allure для шага - allure.step

In pages/home_page.py:

> +        self.driver.switch_to.window(self.driver.window_handles[window_number])
+
+    def wait_url_until_not_about_blank(self, time=10):
+        return WebDriverWait(self.driver, time).until_not(EC.url_to_be("about:blank"))
Необходимо исправить здесь и далее: все вызовы к driver/WebDriverWait должны быть описаны в методах BasePage, а затем вызываться через эти методы в *Page-классах через наследование

In pages/order_page.py:

> +    def input_first_name(self, v: str): return self.set_first_name(v)
+    def input_last_name(self, v: str): return self.set_last_name(v)
+    def input_address(self, v: str): return self.set_address(v)
+    def input_telephone_number(self, v: str): return self.set_phone(v)
+    def choose_subway(self, name: str): return self.select_subway(name)
+
+    # навигация
+    def go_next(self): return self.next_step()
+
+    # «Про аренду»
+    def input_date(self, v: str): return self.set_date(v)
+    def choose_rental_period(self, idx: int): return self.set_rental_period(idx)
+    def input_comment(self, v: str): return self.set_comment(v)
+
+    # оформление
+    def click_order(self): return self.submit_order()
+    def click_accept_order(self): return self.confirm_order()
+    def get_order_number(self): return self.fetch_order_number()
+    def click_go_to_status(self): return self.go_to_status()
+
+    # групповые
+    def fill_user_data(self, data: dict): return self.fill_customer_info(data)
+    def fill_rent_data(self, data: dict): return self.fill_rent_info(data)
Можно лучше: такие алиасы создают путанницу в проектах и подходят лишь в качестве временной меры при большом рефакторинге. Лучше сразу править тесты под новые методы

In tests/test_home_page.py:

> +    @pytest.fixture
+    def home_page(self, driver):
+        """Открывает домашнюю страницу и принимает куки."""
+        page = YaScooterHomePage(driver)
+        page.go_to_site()
+        page.click_cookie_accept()
+        return page
Можно лучше: фикстуры лучше хранить в модуле conftest, это позволит их переиспользовать между модулями и пакетами

In tests/test_home_page.py:

> +    @allure.feature("Кнопки заказа")
+    @allure.story("Заказ через кнопку в шапке")
Необходимо исправить здесь и далее: для аннотации тестовой функции стоит использовать allure.title

In tests/test_order_page.py:

> @@ -0,0 +1,86 @@
+import pytest
+import allure
+from utils.urls import Urls
+from pages.home_page import YaScooterHomePage
+from pages.order_page import YaScooterOrderPage
+from utils.locators import YaScooterOrderPageLocator as Loc
+from
P.S.: хочется закончить уже этот курс :( с началом учебного года времени всё меньше и меньше :(
