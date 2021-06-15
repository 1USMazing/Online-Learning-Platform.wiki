Cerințele specifice procesului de dezvoltare software:

* User stories: https://github.com/1USMazing/Online-Learning-Platform/wiki/User-Stories
* Backlog:
1. Login/Logout (terminat de Dobrescu Dennis);
2. Tipuri Utilizatori (Dobrescu Dennis);
3. Roluri Instructori (Andronie Iustinian);
4. Roluri Studenti (Andronie Iustinian);
5. Lista Cursuri (Dănănău Răzvan);
6. Lista studentilor unui curs (Andronie Iustinian);
7. Creare/Modificare Curs de catre instructor (Andronie Iustinian);
8. Vizualizare informatii Curs (Dănănău Răzvan);
9. Creatorul cursului devine Instructor/Moderator (Dănănău Răzvan);
10. Roluri Administrator (Dobrescu Dennis);
11. Quiz-uri (Dobrescu Dennis);
* UML: [Poza](https://github.com/1USMazing/Online-Learning-Platform/wiki/UML) 
* Source Control: https://github.com/1USMazing/Online-Learning-Platform
* Folosirea unui Build Tool: [Microsoft Visual Studio 2017](https://visualstudio.microsoft.com/vs/older-downloads/)
* Refactoring, Code Standards: De la [acest](https://github.com/1USMazing/Online-Learning-Platform/commit/291d977f1d7ce09e824d4d9751c79193493b33d9) commit încolo codul a fost adus la o formă cât mai lizibilă, așa cum se recomandă și în [C# Coding Standards and Naming Conventions](https://github.com/ktaranov/naming-convention/blob/master/C%23%20Coding%20Standards%20and%20Naming%20Conventions.md#:~:text=C%23%20Coding%20Standards%20and%20Naming%20Conventions%20%20,%20%20No%20%207%20more%20rows%20)
* Design Patterns: Aplicația web Online-Learning-Platform se bazează pe modelul ASP.Net "Model-View-Controller":
  - Exemple de Model: [Course](https://github.com/1USMazing/Online-Learning-Platform/blob/master/ProiectMDS/Models/Course.cs), [Subject](https://github.com/1USMazing/Online-Learning-Platform/blob/master/ProiectMDS/Models/Subject.cs), [Comment](https://github.com/1USMazing/Online-Learning-Platform/blob/master/ProiectMDS/Models/Comment.cs)
  - Exemple de View: [Course](https://github.com/1USMazing/Online-Learning-Platform/tree/master/ProiectMDS/Views/Course), [Subject](https://github.com/1USMazing/Online-Learning-Platform/tree/master/ProiectMDS/Views/Subject), [Comment](https://github.com/1USMazing/Online-Learning-Platform/tree/master/ProiectMDS/Views/Comment)
  - Exemple de Controller: [Course](https://github.com/1USMazing/Online-Learning-Platform/blob/master/ProiectMDS/Controllers/CourseController.cs), [Subject](https://github.com/1USMazing/Online-Learning-Platform/blob/master/ProiectMDS/Controllers/SubjectController.cs), [Comment](https://github.com/1USMazing/Online-Learning-Platform/blob/master/ProiectMDS/Controllers/CommentController.cs)
