# Coding Guidelines for Queue Management
These guidelines provide best practices for creating a queue management web application using Django and HTML/CSS. They emphasize code consistency, readability, and maintainability, including adherence to PEP 8, the importance of comments, testing for high coverage, and ensuring security and accessibility. Following these principles will improve collaboration and overall project quality.
## General Guidelines
* Comments: Use comments to explain complex logic or decisions within the code. Aim for clarity and conciseness.
* Version Control: Use Git for version control and create meaningful commit messages that describe the changes made.
* Code Style: Adhere to [PEP 8](https://www.python.org/dev/peps/pep-0008/) for Python code styling to ensure readability and consistency.
* Code Coverage: Aim for high code coverage in tests (preferably 80% or above) using tools like coverage to identify untested areas.

## 1. Django Project Structure
- **Modular apps**: Keep the project modular with apps that serve specific purposes.
  - Example: `queue_management`, `user_auth`, `notifications`
- **App structure**:
  - `models.py`: Define database models.
  - `views.py`: Handle business logic and HTTP requests.
  - `urls.py`: URL routing.
  - `admin.py`: Manage models via Django Admin.
  - `forms.py`: Form handling and validation.

## 2. Database Models
- **Naming conventions**: Use descriptive, clear model names (e.g., `QueueTask`, `UserProfile`).
- **Field names**: Use `snake_case` for model fields.
- **Field types**: Choose appropriate field types (e.g., `CharField`, `IntegerField`, `ForeignKey`).
- **Migrations**:
  ```bash
  python manage.py makemigrations
  ```

## 3. Logging
- Use Django's logging framework.
- **Log Levels**:
  - `DEBUG`: For development details.
  - `INFO`: For successful runtime events (e.g., job completion).
  - `WARNING`: For non-critical issues.
  - `ERROR`: For failed tasks.
  - `CRITICAL`: For severe issues.

  ```python
  import logging
  logger = logging.getLogger(__name__)

  logger.info('Job completed')
  logger.error('Task failed')
  ```

## 4. Error Handling
- **Global Exception Handling**: Use custom middleware to capture and handle exceptions globally.
- **try-except**: Handle exceptions for critical tasks (e.g., database queries, external API calls).
  ```python
  try:
      # risky operation
  except SomeException as e:
      logger.error(f"Error occurred: {e}")
  ```

- **Meaningful error messages**: Always log exceptions with sufficient details.

## 5. Testing
- **Unit Tests**: Write tests for models, views, forms, and serializers.
  ```python
  from django.test import TestCase
  from .models import QueueTask

  class QueueTaskTest(TestCase):
      def test_create_queue_task(self):
          task = QueueTask.objects.create(name="Test Task", status="pending")
          self.assertEqual(task.status, "pending")
  ```

- **Mocking**: Use mocking to simulate external services during tests.
- **Test Coverage**:
  ```bash
  coverage run --source='.' manage.py test
  coverage report
  ```

- Ensure high test coverage, and run tests on CI server.

## 6. Docstrings
- Write a brief and clear description of each class, method, or function. Include the following:
  - **Purpose**: One line explaining what the function or class does.
  - **Args**: List arguments with their types and purposes.
  - **Returns**: State the return type and what is returned.
  - **Raises**: Mention any exceptions that might be raised.
- **example code**
  ```python
  def add_task(task_queue: list, task: str) -> None:
      """
      Add a task to the task queue.

      :param task_queue: A list that holds the tasks to be processed.
      :param task: A string representing the task to be added to the queue.
      :raises ValueError: If the task is empty or already in the queue.
      """
      if not task:
          raise ValueError("Task cannot be empty.")
      if task in task_queue:
          raise ValueError("Task already exists in the queue.")
    
      task_queue.append(task)
  ```