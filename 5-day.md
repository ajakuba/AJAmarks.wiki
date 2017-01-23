##Tasks: 
* introducing Service (statistic service Package)  where I count different data statisctisc eg:
   - Double countAverageMarkForUser(String userName);
   - Double countAverageMarkForClassroom(String classroomName);
   - Double countAverageMarkForSchool();
   - List<Student> getStudentsAboveSchoolAverage();
   - List<Student> getStudentsAboveStudentAverage(String UserName);
* 14 Integration Test with JUnit for Service Layer using Spring-tests

##Dependencies:
* no new one

##Nice features
* nice stream compositions e.g:
       return markList
                .stream()
                .mapToInt(Mark::getMarkValue)
                .average()
                .orElse(0);
