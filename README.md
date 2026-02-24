# Project Overview

The goal of this project is to develop a comprehensive Fantasy Football (Fantacalcio) Management Platform for private tournaments. The application will allow users to manage their squads, while providing an administrative interface to update match results and player statistics.
Core Features

    1. Passwordless Authentication System
    Instead of traditional passwords, the app will implement a secure login flow using email-based verification codes (OTP). This ensures a modern user experience and simplifies credential management.

    2. User Dashboard (The "Manager" Side)
    Once logged in, users can:

        Create and name their own fantasy team.

        Build and manage their roster according to tournament rules.

        View live rankings and their team's performance.

    3. Admin Panel (The "League Commissioner" Side)
    A dedicated area for tournament organizers to:

        Input match results and individual player ratings (voti).

        Apply bonuses and penalties (goals, assists, cards).

        Trigger the calculation of total scores for each team.

Technical Stack (Exam-Compliant)

To meet the academic requirements, the project will be built using:

    Frontend: React (JavaScript) for a dynamic, single-page interface.

    Backend: Node.js with Express for the API and business logic.

    Database: SQLite for local, file-based data persistence.