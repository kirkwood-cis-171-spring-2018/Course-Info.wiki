- [Exercise 2-1](exercise-2-1)
- [Exercise 5-15](exercise-5-15)
- [Exercise 7-3](exercise-7-3)
- Geometry - Homework
  - [main](https://github.com/chrisortman/exercises/blob/master/chapter-5.2/geometry/geometry.py)
  - [circle](https://github.com/chrisortman/exercises/blob/master/chapter-5.2/geometry/circle.py)
  - [rectangle](https://github.com/chrisortman/exercises/blob/master/chapter-5.2/geometry/rectangle.py)

### Code we wrote in class

```java
package edu.kirkwood.cis171;

import java.text.DecimalFormat;
import java.util.Scanner;

public class Practice {

    public static void main(String[] args) {
        System.out.println("Works");

        /*

            if False:
              print("YES")
            elif True:
              print("???")
            else:
              print("NO")

            keyword <expression>:
              block

            keyword (<expression>) {
              block

             and => &&
             or => ||
             not => !
            }

            nums = range(0,5)
            nums = [1,2,3,4,5]

            for x in nums:
              print(x)

            for i in range(5):
              print(nums[i])


         */

        /* if False and True: */
         if (false && true) {
             System.out.println("YES");
         /* elif True or False: */
         } else if(true || false) {
             System.out.println("else if");
         } else {
             System.out.println("NO");
         }

         int[] nums = {1,2,3,4,5};
         /* range(start, end, step) */
         for (int i = 0; i < 4; i++) {
             int thething = nums[i];

             System.out.println(nums[i]);
         }

         for(int num : nums) {
             System.out.println(num);
         }

         /*
            count = 0
            while count < 4:
              print(nums[count])
              count = count + 1
          */
        Scanner input = new Scanner(System.in);
        DecimalFormat formatter = new DecimalFormat();
        System.out.printf()
        String name = null;
         int count = 0;
         while (count < 4) {
             System.out.println(nums[count]);
             count += 1;
         }

         /* input("Enter a number") */
         System.out.println("Enter a number");
        int userNumber = 0;
        System.out.println(userNumber);
         //if number user types is even print even
         //else print odd
        String name1 = "Chris";
         if ("Chris".equals(name)) {
             System.out.println("You Suck");
         } else {
             System.out.println("You are not suck");
         }

    }

    private static boolean someFunction() {
        return false;
    }
}

```