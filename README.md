# Node class
class Node:
    def __init__(self, data):
        self.data = data      # data is a dictionary
        self.next = None      # pointer to next node

# Linked List class
class LinkedList:
    def __init__(self):
        self.head = None

    # insert at end
    def insert(self, data):
        new_node = Node(data)
        if self.head is None:
            self.head = new_node
            return

        current = self.head
        while current.next:
            current = current.next
        current.next = new_node

    # display linked list
    def display(self):
        current = self.head
        while current:
            print(current.data)
            current = current.next


# -----------------------------
# USING THE LINKED LIST
# -----------------------------

students = LinkedList()

# Adding one student as example
student1 = {
    "name": "Salma Chesang",
    "admission": "CIT/0234",
    "grades": {
        "unit1": 78,
        "unit2": 85,
        "unit3": 90
    }
}

students.insert(student1)

# Add more students to test the linked list
student2 = {
    "name": "Fauzia tatu",
    "admission": "CIS/0001",
    "grades": {
        "unit1": 92,
        "unit2": 88,
        "unit3": 75
    }
}
students.insert(student2)

student3 = {
    "name": "Jane Smith",
    "admission": "CIT/0010",
    "grades": {
        "unit1": 65,
        "unit2": 70,
        "unit3": 80
    }
}
students.insert(student3)

students.display()
