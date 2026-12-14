# Playwright Automation Testing

End-to-end browser automation project built with **Python, Playwright and pytest**. The test script exercises a sample e-commerce journey on [Automation Exercise](https://automationexercise.com/).

## Test coverage
- Open the home page and verify signup/login sections
- Submit sample account-registration details
- Verify the logged-in state
- Search for the product `Blue Top`
- Add a product to the cart and open the checkout flow

## Run locally
```bash
python -m venv .venv
# Windows:
.venv\\Scripts\\activate

pip install -r requirements.txt
playwright install
pytest -s test_login.py
```

Generate an HTML test report:
```bash
pytest test_login.py --html=report.html --self-contained-html
```

## GitHub Pages
The `index.html` and `style.css` files in this repository provide a static project showcase. GitHub Pages hosts this showcase; it does **not** run the Python Playwright test. To publish this page, configure **Settings → Pages → Deploy from a branch → main → /(root)**.

## Important
- The test uses sample registration data. Review it before running.
- The public practice website may change, so tests can fail if its UI changes.
- This repository does not include a GitHub Actions workflow for running tests or publishing generated reports. The Pages site is a static showcase unless a workflow is added separately.
