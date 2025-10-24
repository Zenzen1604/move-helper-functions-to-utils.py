# move-helper-functions-to-utils.py
# utils.py import os  def read_tasks(file="tasks.txt"):     if not os.path.exists(file):         open(file, "w").close()     with open(file, "r") as f:         return f.readlines()  def write_tasks(tasks, file="tasks.txt"):     with open(file, "w") as f:         f.writelines(tasks)
