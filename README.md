# CGPA-calculator-using-Flex-and-Bison
## Name: KESAVAN S
## Reg. No.: 212224230121
## Aim

To create a CGPA Calculator using Flex and Bison that allows users to enter grades and credits for multiple semesters through a menu-driven interface and computes GPA and CGPA.

## Algorithm

1. Start the program.
2. Display menu options:
     → Add Subject
     → Next Semester
     → Finish Program
3. Read grade and credit for each subject.
4. Convert grade to grade points using grade_to_point().

5. Calculate semester GPA:
        GPA= ∑(GradePoint×Credit)/∑Credit
	​
6. Store GPA of each semester.
7. When user selects Next Semester, display current semester GPA.
8. When user selects Finish Program:
9. Calculate final CGPA.
10. Display CGPA.
11. Stop.

## Flex Program (cgpa.l):
```
%{
#include "cgpa.tab.h"
#include <string.h>
%}

%%

"1"         { return MENU1; }
"2"         { return MENU2; }
"3"         { return MENU3; }

"O"         { strcpy(yylval.grade,"O"); return GRADE; }
"A+"        { strcpy(yylval.grade,"A+"); return GRADE; }
"A"         { strcpy(yylval.grade,"A"); return GRADE; }
"B+"        { strcpy(yylval.grade,"B+"); return GRADE; }
"B"         { strcpy(yylval.grade,"B"); return GRADE; }
"C"         { strcpy(yylval.grade,"C"); return GRADE; }
"P"         { strcpy(yylval.grade,"P"); return GRADE; }
"F"         { strcpy(yylval.grade,"F"); return GRADE; }

[0-9]+      {
                yylval.credit = atoi(yytext);
                return NUMBER;
            }

[ \t\n]     ;

.           ;

%%

```

## Bison Program (cgpa.y):
```
%{
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int yylex();
void yyerror(const char *s);

float sem_points = 0;
int sem_credits = 0;

float cgpa_sum = 0;
int semester_count = 0;

float grade_to_point(char *grade)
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
    char grade[5];
    int credit;
}

%token MENU1 MENU2 MENU3
%token <grade> GRADE
%token <credit> NUMBER

%%

program:
      actions
      ;

actions:
      actions action
    |
      ;

action:
      MENU1 GRADE NUMBER
      {
          float gp = grade_to_point($2);
          sem_points += gp * $3;
          sem_credits += $3;

          printf("Subject Added: Grade=%s Credit=%d\n",
                  $2,$3);
      }

    | MENU2
      {
          if(sem_credits > 0)
          {
              float gpa = sem_points / sem_credits;

              semester_count++;
              cgpa_sum += gpa;

              printf("\nSemester %d GPA = %.2f\n\n",
                     semester_count,gpa);

              sem_points = 0;
              sem_credits = 0;
          }
      }

    | MENU3
      {
          if(sem_credits > 0)
          {
              float gpa = sem_points / sem_credits;

              semester_count++;
              cgpa_sum += gpa;

              printf("\nSemester %d GPA = %.2f\n",
                     semester_count,gpa);
          }

          printf("\nFinal CGPA = %.2f\n",
                 cgpa_sum/semester_count);

          exit(0);
      }
      ;

%%

void yyerror(const char *s)
{
    printf("Error: %s\n",s);
}

int main()
{
    printf("CGPA Calculator\n");
    printf("1. Semester 1 GPA =\n");
    printf("2. Semester 2 GPA =\n");
    printf("3. Final CGPA ");

    yyparse();
    return 0;
}
```
## Output:

1. Semester 1 GPA = 8.00
2. Semester 2 GPA = 10.00
3. Final CGPA = 8.75

## Result:

The Flex and Bison based CGPA Calculator successfully accepts grades and credits, computes semester-wise GPA, and displays the final CGPA.
