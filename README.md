# cgpa_calculator
# NAME: SANTHIYA B(212224230247),ABINAYA A(212224230004),AYSHWARIYA J(2122242300030)
# DATE: 25.05.2026

# AIM:

To develop a menu-driven CGPA Calculator using Flex and Bison that accepts grades and credits for multiple semesters and calculates Semester GPA and Final CGPA automatically.

# PROCEDURE:

Create a Flex file (cg.l) to recognize:
Grades: O, A+, A, B+, B, C, P, F
Credits (numbers)
Menu options: 1, 2, 3
Create a Bison file (cg.y) to define grammar rules for:
Adding subjects
Moving to next semester
Finishing the program
Use yylval to transfer:
Grade values
Credit values
from Flex to Bison.
Implement grade_to_point() function to convert grades into grade points.
Calculate GPA using:

GPA=
∑credits
∑(grade point×credit)
	
Calculate Final CGPA using:

CGPA=
∑(total credits)
∑(total grade points)
	​
Compile the program using:
bison -d cg.y
flex cg.l
gcc cg.tab.c lex.yy.c -o cg
Execute the program and enter semester details.

# PROGRAM:
CGPA.l
```
%{
#include "cg0247.tab.h"
#include <stdlib.h>
#include <string.h>
%}

%%

^1[ \t]*\n      { return MENU1; }
^2[ \t]*\n      { return MENU2; }
^3[ \t]*\n      { return MENU3; }

"O"             { yylval.grade = strdup("O"); return GRADE; }
"A\\+"          { yylval.grade = strdup("A+"); return GRADE; }
"A"             { yylval.grade = strdup("A"); return GRADE; }
"B\\+"          { yylval.grade = strdup("B+"); return GRADE; }
"B"             { yylval.grade = strdup("B"); return GRADE; }
"C"             { yylval.grade = strdup("C"); return GRADE; }
"P"             { yylval.grade = strdup("P"); return GRADE; }
"F"             { yylval.grade = strdup("F"); return GRADE; }

[0-9]+          {
                    yylval.credit = atoi(yytext);
                    return NUMBER;
                }

\n              ;

[ \t]+          ;

.               { printf("Invalid Input\n"); }

%%

int yywrap()
{
    return 1;
}
```

CGPA.y
```
%{
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int yylex();
void yyerror(const char *s);

float total_points = 0;
float total_credits = 0;

float sem_points = 0;
float sem_credits = 0;

int semester = 1;

float grade_to_point(char grade[])
{
    if(strcmp(grade,"O")==0) return 10;
    if(strcmp(grade,"A+")==0) return 9;
    if(strcmp(grade,"A")==0) return 8;
    if(strcmp(grade,"B+")==0) return 7;
    if(strcmp(grade,"B")==0) return 6;
    if(strcmp(grade,"C")==0) return 5;
    if(strcmp(grade,"P")==0) return 4;
    return 0;
}
%}

%union
{
    int credit;
    char grade[5];
}

%token MENU1 MENU2 MENU3
%token <grade> GRADE
%token <credit> NUMBER

%%

program:
        | program statement
        ;

statement:
          MENU1 GRADE NUMBER
          {
              float gp = grade_to_point($2);

              sem_points += gp * $3;
              sem_credits += $3;

              total_points += gp * $3;
              total_credits += $3;
          }

        | MENU2
          {
              printf("Semester %d GPA = %.2f\n",
                      semester,
                      sem_points/sem_credits);

              semester++;

              sem_points = 0;
              sem_credits = 0;
          }

        | MENU3
          {
              if(sem_credits != 0)
              {
                  printf("Semester %d GPA = %.2f\n",
                          semester,
                          sem_points/sem_credits);
              }

              printf("Final CGPA = %.2f\n",
                      total_points/total_credits);

              exit(0);
          }
        ;

%%

void yyerror(const char *s)
{
    printf("Error: %s\n", s);
}

int main()
{
    printf("1 -> Add Subject\n");
    printf("2 -> Next Semester\n");
    printf("3 -> Finish\n");

    yyparse();

    return 0;
}
```
# OUTPUT:
<img width="1020" height="780" alt="Screenshot 2026-05-25 083823" src="https://github.com/user-attachments/assets/a0b3f87c-c5e6-4aee-81f3-ccf1fe86053b" />
# RESULT:

The CGPA Calculator was successfully implemented using Flex and Bison. The program correctly accepts grades and credits for multiple semesters, computes Semester GPA, and displays the Final CGPA using a menu-driven interface.
