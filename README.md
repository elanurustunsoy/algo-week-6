class Me:
    def __init__(self, name='', age=0, gender=''):
        self.name = name
        self.gender = gender
        self.age = age
        self.classroom = []

    def show_my_cv(self):
        print('my name is{} and ı am {} years old'.format(self.name, self.age, self.gender))

    def add_student(self, student):
        self.classroom.append(student)               #ELANUR USTUNSOY

    def show_classroom(self):
        for student in self.classroom:
            print(student)
