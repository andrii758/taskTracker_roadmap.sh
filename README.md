# Task Tracker.
The application run from the command line, accept user actions and inputs as arguments, and store the tasks in a JSON file.

The user be able to:

    Add, Update, and Delete tasks

    Mark a task as in progress or done

    List all tasks

    List all tasks that are done

    List all tasks that are not done

    List all tasks that are in progress


Example.

```bash
# Adding a new task
python3 main.py add "Buy groceries"
# Output: Task added successfully (ID: 1)

# Updating and deleting tasks
python3 main.py update 1 "Buy groceries and cook dinner"
python3 main.py delete 1

# Marking a task as in progress or done
python3 main.py mark-in-progress 1
python3 main.py mark-done 1

# Listing all tasks
python3 main.py list

# Listing tasks by status
python3 main.py list done
python3 main.py list todo
python3 main.py list in-progress

https://roadmap.sh/projects/task-tracker
