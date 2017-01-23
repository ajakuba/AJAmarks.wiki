##Tasks: 
* 20 Unit test using JUnit / Mockito

##Dependencies:
* mockito-all - responsible for mocking objects
* quava - used for Precondition class and its static methods to validate methods arguments. By introducing it I improved all methods in ClassroomService

##Nice features
* guava 
   - Preconditions.checkArgument(id > 0, "Id number can't be less than 1");

   is cleaner then 
   - if(id<1)
   -          throw new IllegalArgumentException("Id number can't be less than 1");