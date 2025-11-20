#include <stdio.h>
#include <stdlib.h>
#include <string.h>

struct account {
    int acc_no;
    char name[50];
    float balance;
};

void create_account();
void display_all();
void deposit_money();
void withdraw_money();
void check_balance();
void delete_account();

int main() {
    int choice;
    while (1) {
        printf("\n===== BANK ACCOUNT MANAGEMENT SYSTEM =====\n");
        printf("1. Create New Account\n");
        printf("2. Display All Accounts\n");
        printf("3. Deposit Money\n");
        printf("4. Withdraw Money\n");
        printf("5. Check Balance\n");
        printf("6. Delete Account\n");
        printf("7. Exit\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1: create_account(); break;
            case 2: display_all(); break;
            case 3: deposit_money(); break;
            case 4: withdraw_money(); break;
            case 5: check_balance(); break;
            case 6: delete_account(); break;
            case 7: exit(0);
            default: printf("Invalid choice!\n");
        }
    }
    return 0;
}

void create_account() {
    struct account acc;
    FILE *fp = fopen("bank.txt", "ab");
    if (fp == NULL) {
        printf("Error opening file!\n");
        return;
    }
    printf("Enter Account Number: ");
    scanf("%d", &acc.acc_no);
    printf("Enter Name: ");
    getchar();
    gets(acc.name);
    printf("Enter Initial Deposit: ");
    scanf("%f", &acc.balance);

    fwrite(&acc, sizeof(acc), 1, fp);
    fclose(fp);
    printf("Account created successfully!\n");
}

void display_all() {
    struct account acc;
    FILE *fp = fopen("bank.txt", "rb");
    if (fp == NULL) {
        printf("No data found!\n");
        return;
    }
    printf("\n---- All Accounts ----\n");
    while (fread(&acc, sizeof(acc), 1, fp)) {
        printf("Account No: %d\nName: %s\nBalance: %.2f\n\n", acc.acc_no, acc.name, acc.balance);
    }
    fclose(fp);
}

void deposit_money() {
    int acc_no;
    float amount;
    struct account acc;
    FILE *fp = fopen("bank.txt", "rb+");
    if (fp == NULL) {
        printf("File not found!\n");
        return;
    }
    printf("Enter Account Number: ");
    scanf("%d", &acc_no);
    printf("Enter Amount to Deposit: ");
    scanf("%f", &amount);

    while (fread(&acc, sizeof(acc), 1, fp)) {
        if (acc.acc_no == acc_no) {
            acc.balance += amount;
            fseek(fp, -sizeof(acc), SEEK_CUR);
            fwrite(&acc, sizeof(acc), 1, fp);
            printf("Amount deposited successfully!\n");
            fclose(fp);
            return;
        }
    }
    printf("Account not found!\n");
    fclose(fp);
}

void withdraw_money() {
    int acc_no;
    float amount;
    struct account acc;
    FILE *fp = fopen("bank.txt", "rb+");
    if (fp == NULL) {
        printf("File not found!\n");
        return;
    }
    printf("Enter Account Number: ");
    scanf("%d", &acc_no);
    printf("Enter Amount to Withdraw: ");
    scanf("%f", &amount);

    while (fread(&acc, sizeof(acc), 1, fp)) {
        if (acc.acc_no == acc_no) {
            if (acc.balance >= amount) {
                acc.balance -= amount;
                fseek(fp, -sizeof(acc), SEEK_CUR);
                fwrite(&acc, sizeof(acc), 1, fp);
                printf("Withdrawal successful!\n");
            } else {
                printf("Insufficient balance!\n");
            }
            fclose(fp);
            return;
        }
    }
    printf("Account not found!\n");
    fclose(fp);
}

void check_balance() {
    int acc_no;
    struct account acc;
    FILE *fp = fopen("bank.txt", "rb");
    if (fp == NULL) {
        printf("File not found!\n");
        return;
    }
    printf("Enter Account Number: ");
    scanf("%d", &acc_no);

    while (fread(&acc, sizeof(acc), 1, fp)) {
        if (acc.acc_no == acc_no) {
            printf("Account No: %d\nName: %s\nBalance: %.2f\n", acc.acc_no, acc.name, acc.balance);
            fclose(fp);
            return;
        }
    }
    printf("Account not found!\n");
    fclose(fp);
}

void delete_account() {
    int acc_no, found = 0;
    struct account acc;
    FILE *fp = fopen("bank.txt", "rb");
    FILE *temp = fopen("temp.txt", "wb");

    if (fp == NULL) {
        printf("File not found!\n");
        return;
    }

    printf("Enter Account Number to Delete: ");
    scanf("%d", &acc_no);

    while (fread(&acc, sizeof(acc), 1, fp)) {
        if (acc.acc_no != acc_no) {
            fwrite(&acc, sizeof(acc), 1, temp);
        } else {
            found = 1;
        }
    }

    fclose(fp);
    fclose(temp);

    remove("bank.txt");
    rename("temp.txt", "bank.txt");

    if (found)
        printf("Account deleted successfully!\n");
    else
        printf("Account not found!\n");
}
