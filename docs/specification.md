# **Desk Pomodoro - Specifications**

## 1. Overview
### 1.1 Purpose

The Pomodoro Timer is a productivity tool that helps users manage their time using the Pomodoro Technique. It alternates between **20-30 minute focused work sessions** and **5-15 minute short breaks**, with a **20-30 minute long break** after 4 work sessions.

### 1.2 Scope

This document describes the functional requirements, user interactions, and system architecture for the Desk Pomodoro



## 2. Functional requirements
### 2.1 User Interface (UI)
- **Display**: 
Current session type (Work/Break) + remaining time.
- **Buttons**:
  - Choice 1
  - Choice 2
  - Choice 3
  - (Optional) Long press cancel cycle
- **Visual Feedback**:
  - Circular timer animation
  - Color coding (Bright color for work, Dark color for break).

### 2.2 User interactions
**Choose mode**
- Left button: Plant mode
- Middle button: Cat mode
- Right button: Fox mode

**Choose Work time**
- Left button: 20min
- Middle button: 25min
- Right button: 30min

**Choose Short break time**
- Left button: 5min
- Middle button: 10min
- Right button: 15min

**Choose Long break time**
- Left button: 20min
- Middle button: 25min
- Right button: 30min


## 3. System architecture
### 3.1 Components

### 3.2 State Machine

### 3.3 UML

### 3.4 Sequence diagram
#### System Initialization
1. The Pomodoro system powers on.
2. The Manager starts.
3. The Manager requests the Configurator to start.
4. The Configurator asks the Display to show the General Configuration page.
5. The Configurator waits for input from the ButtonManager.
6. The ButtonManager waits for input from a Button.
7. The user presses a button.
8. The Button notifies the ButtonManager that it has been pressed.
9. The ButtonManager notifies the Configurator.
10. The Configurator asks the Display to show the Visual Configuration page.
------------------------
11. The Configurator waits for input from the ButtonManager.
12. The ButtonManager waits for a Button event.
13. The user presses a button.
14. The Button notifies the ButtonManager.
15. The ButtonManager notifies the Configurator.
16. The Configurator asks the Display to show the Work Time Configuration page.
--------------------

17. The Configurator waits for input from the ButtonManager.
18. The ButtonManager waits for a Button event.
19. The user presses a button.
20. The Button notifies the ButtonManager.
21. The ButtonManager notifies the Configurator.
22. The Configurator asks the Display to show the Short Break Configuration page.
23. The Configurator waits for input from the ButtonManager.
24. The ButtonManager waits for a Button event.
25. The user presses a button.
26. The Button notifies the ButtonManager.
27. The ButtonManager notifies the Configurator.
28. The Configurator asks the Display to show the Long Break Configuration page.
29. The Configurator waits for input from the ButtonManager.
30. The ButtonManager waits for a Button event.
31. The user presses a button.
32. The Button notifies the ButtonManager.
33. The ButtonManager notifies the Configurator.
34. The Configurator informs the Manager that the configuration is complete.
35. The Manager starts the CycleManager.

#### Work / Short Break Cycle (Repeated 3 Times)
1. The CycleManager asks the Display to show the Work page.
2. The CycleManager turns on the LedRing.
3. The CycleManager starts the Timer.
4. The Timer periodically notifies the CycleManager of its progress.
5. The CycleManager turns off one LED section to indicate elapsed time.
6. When the countdown finishes, the Timer notifies the CycleManager.
7. The CycleManager turns off the LedRing.
8. The CycleManager asks the Display to show the Short Break page.
9. The CycleManager turns on the LedRing.
10. The CycleManager starts the Timer.
11. The Timer periodically notifies the CycleManager of its progress.
12. The CycleManager turns off one LED section at each interval.
13. When the countdown finishes, the Timer notifies the CycleManager.
14. The CycleManager turns off the LedRing.

#### This work/short-break cycle is repeated three times.

1. Final Work / Long Break Cycle
2. The CycleManager asks the Display to show the Work page.
3. The CycleManager turns on the LedRing.
4. The CycleManager starts the Timer.
5. The Timer periodically notifies the CycleManager of its progress.
6. The CycleManager turns off one LED section at each interval.
7. When the countdown finishes, the Timer notifies the CycleManager.
8. The CycleManager turns off the LedRing.
9. The CycleManager asks the Display to show the Long Break page.
10. The CycleManager turns on the LedRing.
11. The CycleManager starts the Timer.
12. The Timer periodically notifies the CycleManager of its progress.
13. The CycleManager turns off one LED section at each interval.
14. When the countdown finishes, the Timer notifies the CycleManager.
15. The CycleManager turns off the LedRing.
16. The CycleManager informs the Manager that the Pomodoro cycle is complete.

[Sequence diagram  plantUML](/docs/sequence_diagram.plantuml)


- Pomodoro s'allume
- Gestionnaire démarre
- Gestionnaire demande de démarer Configurateur
- Configurateur demande à l'Afficheur d'afficher la page de Configuration générale
- Configurateur attend information BouttonManager
- BouttonManager attend une réponse de Boutton
- **Utilisateur appui sur un Bouton**
- Boutton dit à BouttonManager qu'il est appuyé
- BouttonManager dit à Configurateur que Bouton est appuyé
- Configurateur demande à l'Afficheur d'afficher la page de Configuration du visuel
- Configurateur attend information BouttonManager
- BouttonManager attend une réponse de Boutton
- **Utilisateur appui sur un Bouton**
- Boutton dit à BouttonManager qu'il est appuyé
- BouttonManager dit à Configurateur que Bouton est appuyé
- Configurateur demande à l'Afficheur d'afficher la page de Configuration du temps de travail
- Configurateur attend information BouttonManager
- BouttonManager attend une réponse de Boutton
- **Utilisateur appui sur un Bouton**
- Boutton dit à BouttonManager qu'il est appuyé
- BouttonManager dit à Configurateur que Bouton est appuyé
- Configurateur demande à l'Afficheur d'afficher la page de Configuration du temps de pause courte
- Configurateur attend information BouttonManager
- BouttonManager attend une réponse de Boutton
- **Utilisateur appui sur un Bouton**
- Boutton dit à BouttonManager qu'il est appuyé
- BouttonManager dit à Configurateur que Bouton est appuyé
- Configurateur demande à l'Afficheur d'afficher la page de Configuration du temps de pause longue
- Configurateur attend information BouttonManager
- BouttonManager attend une réponse de Boutton
- **Utilisateur appui sur un Bouton**
- Boutton dit à BouttonManager qu'il est appuyé
- BouttonManager dit à Configurateur que Bouton est appuyé
- Configurateur dit à Gestionnaire qu'il a terminé
- Gestionnaire demande à Cycleur de démarer

Ce cycle est répété 3 fois:
- Cycleur demande à l'Afficheur d'afficher la page de travail
- Cycleur demande à l'Eclairage de s'allumer
- Cycleur démarre Timer
- Timer demande a Cycle tout les X temps
- Cycleur éteind la section d'Eclairage
- Timer dit à Cycleur qui à terminer
- Cycleur éteind Eclairage
- Cycleur demande à l'Afficheur d'afficher la page de pause courte
- Cycleur demande à l'Eclairage de s'allumer
- Cycleur démarre Timer
- Timer demande a Cycle tout les X temps
- Cycleur éteind la section d'Eclairage
- Timer dit à Cycleur qui à terminer
- Cycleur éteind Eclairage

Ce cycle se termine ici

- Cycleur demande à l'Afficheur d'afficher la page de travail
- Cycleur demande à l'Eclairage de s'allumer
- Cycleur démarre Timer
- Timer demande a Cycle tout les X temps
- Cycleur éteind la section d'Eclairage
- Timer dit à Cycleur qui à terminer
- Cycleur éteind Eclairage
- Cycleur demande à l'Afficheur d'afficher la page de pause longue
- Cycleur demande à l'Eclairage de s'allumer
- Cycleur démarre Timer
- Timer demande a Cycle tout les X temps
- Cycleur éteind la section d'Eclairage
- Timer dit à Cycleur qui à terminer
- Cycleur éteind Eclairage
- Cycleur dit que le cycle est terminé à Gestionnaire
