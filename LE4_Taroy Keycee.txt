#include <stdio.h>

int main() {
    char name[50], section[20], grade1_str[3], grade2_str[3], grade3_str[3], grade4_str[3]; 
    float grade1, grade2, grade3, grade4, average;
    char remarks[20];


    printf("Enter Complete Name: ");
    fgets(name, sizeof(name), stdin);

    printf("Enter Section: ");
    fgets(section, sizeof(section), stdin);

   
    printf("\nEnter 1st Quarter Grade: ");
    scanf("%f", &grade1);

    printf("Enter 2nd Quarter Grade: ");
    scanf("%f", &grade2);

    printf("Enter 3rd Quarter Grade: ");
    scanf("%f", &grade3);

    printf("Enter 4th Quarter Grade: ");
    scanf("%f", &grade4);

   
    average = (grade1 + grade2 + grade3 + grade4) / 4;

   
    if (average >= 90 && average <= 100) {
        printf(remarks, "Outstanding");
    } else if (average >= 85 && average <= 89) {
        sprintf(remarks, "Very Satisfactory");
    } else if (average >= 80 && average <= 84) {
        sprintf(remarks, "Satisfactory");
    } else if (average >= 75 && average <= 79) {
        sprintf(remarks, "Fair");
    } else {
        sprintf(remarks, "Failed");
    }

   
    printf("\nStudent: %s", name);
    printf("Section: %s", section);
    printf("General Average: %.2f\n", average);
    printf("Remarks: %s\n", remarks);

    return 0;
}