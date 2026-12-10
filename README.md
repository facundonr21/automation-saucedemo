# Framework de Automatización de Pruebas (UI + API)

Framework de pruebas automatizadas en **Python** con **Pytest**, **Selenium WebDriver** (Page Object Model) y **Requests**, con reportes HTML, capturas en fallos, logging y ejecución en **GitHub Actions**.

## Tecnologías Utilizadas
- **Python 3.10+**
- **Pytest** y **pytest-html**
- **Selenium WebDriver** + **webdriver-manager**
- **Requests**
- **Git** y **GitHub Actions**

## Estructura del Proyecto
- `config/`: Configuración general (`settings.py`).
- `data/`: Datos parametrizados en CSV y JSON.
- `pages/`: Clases Page Object (`BasePage`, `LoginPage`, `InventoryPage`, `CartPage`, `CheckoutPage`).
- `tests/ui/`: Pruebas de interfaz sobre `saucedemo.com`.
- `tests/api/`: Pruebas de API REST sobre `jsonplaceholder.typicode.com`.
- `utils/`: Utilidades de carga de datos y logging.
- `reports/`: Reportes HTML, logs y capturas de pantalla ante fallos.

## Instalación
```bash
git clone [https://github.com/](https://github.com/)<tu-usuario>/qa-automation-framework.git
cd qa-automation-framework
python -m venv .venv
# Windows: .venv\Scripts\activate
# Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt