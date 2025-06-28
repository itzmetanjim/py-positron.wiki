# Contributing

Thank you for your interest in improving PyPositron! Please follow these guidelines.

## Code of Conduct

Be respectful and follow the [Contributor Covenant](https://www.contributor-covenant.org/).

## Setup

1. Fork the repo  
2. Clone your fork  
   ```bash
   git clone https://github.com/<you>/py-positron.git
   cd py-positron
   ```
3. Install dev dependencies  
   ```bash
   pip install -r requirements-dev.txt
   ```

## Development

- **Formatting**: run [Black](https://black.readthedocs.io/)  
  ```bash
  black .
  ```
- **Linting**: run [flake8](https://flake8.pycqa.org/)  
  ```bash
  flake8 src tests
  ```
- **Testing**: run [pytest](https://pytest.org/)  
  ```bash
  pytest
  ```

## Pull Requests

1. Create a feature branch: `git checkout -b feature/my-new-feature`  
2. Commit changes with clear messages  
3. Push to your fork: `git push origin feature/my-new-feature`  
4. Open a Pull Request against `main` branch  
5. Fill out the PR template; link to any related issues  

We appreciate small, focused PRs that include tests and documentation updates.
