Angular dev setup in Window 10 SOP

1. Check node already install or not:
 * **node --version**	
2. If not install, Install node. Download @ nodejs.org
3. After install node, check again node version:
 * **node --version**	
4. Check npm
* **npm --version**
5. Install angular package:
* **npm install -g @angular/cli**
* Insert password
6. When done install, Check angular installation:
* **ng --version**	
7. Verify angular installation by creating a new project:
* **ng new hello-world**
8. Verify installation by running new project in web server:
* **ng serve --port 4200 -o**
9. When webpack sever finish compile, it will open the project file in browser at: 
* **http://localhost:4200**