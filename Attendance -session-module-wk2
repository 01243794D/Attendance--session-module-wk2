#include <iostream>
#include <vector>
#include "AttendanceSession.h"

using namespace std;

vector<AttendanceSession> sessions;

void createSession() {
    string code, date, time;
    int duration;

    cout << "\nEnter Course Code: ";
    cin >> code;

    cout << "Enter Date (YYYY-MM-DD): ";
    cin >> date;

    cout << "Enter Start Time (HH:MM): ";
    cin >> time;

    cout << "Enter Duration (minutes): ";
    cin >> duration;

    AttendanceSession newSession(code, date, time, duration);
    sessions.push_back(newSession);

    cout << "\nLecture session created successfully!\n";
}

void viewSessions() {
    if (sessions.empty()) {
        cout << "\nNo lecture sessions available.\n";
        return;
    }

    for (int i = 0; i < sessions.size(); i++) {
        cout << "\nSession " << i + 1 << ":";
        sessions[i].displaySession();
    }
}

int main() {
    int choice;

    do {
        cout << "\n===== DIGITAL ATTENDANCE SYSTEM =====\n";
        cout << "1. Create Lecture Session\n";
        cout << "2. View All Sessions\n";
        cout << "0. Exit\n";
        cout << "Enter choice: ";
        cin >> choice;

        switch (choice) {
            case 1:
                createSession();
                break;
            case 2:
                viewSessions();
                break;
            case 0:
                cout << "\nExiting program...\n";
                break;
            default:
                cout << "\nInvalid choice! Please try again.\n";
        }

    } while (choice != 0);

    return 0;
}
