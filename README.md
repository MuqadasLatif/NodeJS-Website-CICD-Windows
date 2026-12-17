# Muqadas Latif | DevOps Portfolio

A personal portfolio website built with Node.js (Express), deployed to a Windows environment by a Jenkins pipeline. PM2 keeps the app running and IIS forwards web requests to it.

## Pipeline Overview

```
Developer -> GitHub -> Jenkins -> Windows
 (git push)  (webhook) (install, copy, restart)

Browser -> IIS (port 8083) -> Node.js app managed by PM2 (port 3000)
```

## Technologies

| Tool | Purpose |
|---|---|
| Node.js 24 and npm | Run the app and install packages |
| Express | Web server (`server.js`) |
| HTML, CSS and JavaScript | The portfolio page (`public/`) |
| Git and GitHub | Source code storage |
| Jenkins | CI/CD pipeline |
| PM2 | Keeps the Node.js app running and restarts it |
| IIS (URL Rewrite + ARR) | Reverse proxy in front of the app |

## Project Structure

```
.
├── public/            # Website files (index.html, style.css, script.js)
├── server.js          # Node.js server
├── web.config         # IIS reverse proxy rule
├── package.json       # Project details and packages
├── package-lock.json  # Exact package versions
├── Dockerfile         # Container build file
├── Jenkinsfile        # Pipeline definition
└── README.md
```

## 1. Run Locally

**Requirement:** Node.js (LTS, Windows installer).

Open PowerShell in the project folder, then run:

```powershell
npm ci
node server.js
```

- `npm ci` (`ci` = clean install) installs the exact packages listed in `package-lock.json`.
- `node server.js` starts the website (`node` runs the file `server.js`).

Open **http://localhost:3000**. Press **Ctrl+C** to stop.

## 2. Push to GitHub

`node_modules/` must be listed in `.gitignore`; Jenkins recreates it on every build.

```powershell
git status
git add .
git commit -m "Your message"
git push
```

- `git status` shows which files changed.
- `git add .` stages the changes (`.` = everything in the current folder).
- `git commit -m "Your message"` saves the staged changes (`-m` = message).
- `git push` uploads the commits to GitHub.

## 3. Prepare the Windows Environment (one time)

Install:

- Git for Windows
- Jenkins, with the **NodeJS** plugin
- PM2
- ngrok (gives GitHub a public address for Jenkins)
- IIS (**Turn Windows features on or off** > **Internet Information Services**)
- The **URL Rewrite** and **Application Request Routing (ARR)** modules, using their installers from Microsoft

Close and reopen **IIS Manager** after installing the modules.

In **Manage Jenkins > Tools > NodeJS installations**, add Node.js 24 with the name `NodeJS-24`. The name must match the `Jenkinsfile`.

Install PM2 (Command Prompt):

```bat
npm install -g pm2
```

- `npm install` downloads a package.
- `-g` installs it globally, so the command works from any folder.
- `pm2` is the package name.

The `Jenkinsfile` expects PM2 in `C:\Users\dell\AppData\Roaming\npm`. Change this path if your Windows user is different.

## 4. Jenkins Job (one time)

1. **New Item**, name it `NodeJS-Website-CICD-Windows`, choose **Pipeline**, click **OK**.
2. Under **Pipeline**, set:
   - **Definition:** Pipeline script from SCM
   - **SCM:** Git
   - **Repository URL:** `https://github.com/MuqadasLatif/NodeJS-Website-CICD-Windows.git`
   - **Branch:** `*/main`
   - **Script Path:** `Jenkinsfile`
3. Under **Triggers**, tick **GitHub hook trigger for GITScm polling**.
4. Click **Save**, then click **Build Now** once.

**GitHub webhook:** with ngrok running, go to the repository's **Settings > Webhooks > Add webhook**:

- **Payload URL:** `https://<your-ngrok-address>/github-webhook/`
- **Content type:** `application/json`
- **Event:** **Just the push event**

After this, every push to `main` starts the pipeline automatically.

## 5. Jenkinsfile

```groovy
pipeline {

    agent any

    tools {
        nodejs "NodeJS-24"
    }

    stages {

        stage('Checkout Code') {
            steps {
                git branch: 'main',
                url: 'https://github.com/MuqadasLatif/NodeJS-Website-CICD-Windows.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'npm install'
            }
        }

        stage('Deploy Files') {
            steps {
                bat '''
                xcopy "%WORKSPACE%\\*" "C:\\inetpub\\wwwroot\\NodeJS-Website-CICD-Windows\\" /E /I /Y
                '''
            }
        }

        stage('Restart Application') {
            steps {
                bat '''
                set "PATH=%PATH%;C:\\Users\\dell\\AppData\\Roaming\\npm"
                pm2 restart NodeJS-Website-Portfolio
                '''
            }
        }

    }
}
```

| Stage | What it does |
|---|---|
| Checkout Code | Downloads the `main` branch from GitHub |
| Install Dependencies | Installs the packages |
| Deploy Files | Copies the workspace into the IIS folder |
| Restart Application | Restarts the app in PM2 so it loads the new code |

### Commands explained

`bat` runs a Windows command from Jenkins.

`npm install` installs the packages listed in `package.json`.

`xcopy "%WORKSPACE%\*" "C:\inetpub\wwwroot\NodeJS-Website-CICD-Windows\" /E /I /Y`

| Part | Meaning |
|---|---|
| `xcopy` | Copies files and folders |
| `"%WORKSPACE%\*"` | Source: everything in the Jenkins job folder |
| `"C:\inetpub\...\"` | Destination folder |
| `/E` | Includes all subfolders, even empty ones |
| `/I` | Treats the destination as a folder |
| `/Y` | Overwrites files without asking |

In the `Jenkinsfile`, `\\` is written for a single `\`.

`set "PATH=%PATH%;C:\Users\dell\AppData\Roaming\npm"` adds the PM2 folder to the search path for this step. `set` assigns a variable, `%PATH%` is the current value, and `;` separates folders.

`pm2 restart NodeJS-Website-Portfolio` restarts the app registered in PM2 under that name.

## 6. First Run and IIS Website Configuration (one time)

**a. Copy the files:** the first build copies the project files to the IIS website directory. The **Restart Application** stage stays red until the app is started in the next step.

**b. Start the app** (Command Prompt as Administrator, using the same Windows account and PM2 home that Jenkins uses):

```bat
cd /d C:\inetpub\wwwroot\NodeJS-Website-CICD-Windows
pm2 start server.js --name NodeJS-Website-Portfolio
pm2 save
```

- `cd /d <folder>` changes the folder (`/d` also changes the drive).
- `pm2 start server.js` starts the app in the background.
- `--name NodeJS-Website-Portfolio` gives it the name the pipeline restarts.
- `pm2 save` saves the process list so it can be restored with `pm2 resurrect`.

**c. Create the site** in **IIS Manager**:

1. Right-click **Sites** and choose **Add Website**.
2. Enter a **Site name**, set **Physical path** to `C:\inetpub\wwwroot\NodeJS-Website-CICD-Windows`, set **Port** to `8083`, and click **OK**.

**d. Enable the ARR proxy** (Once at the IIS Server Level):

1. In **IIS Manager**, click the **computer name** on the left.
2. Double-click **Application Request Routing Cache**.
3. Click **Server Proxy Settings** on the right.
4. Tick **Enable proxy** and click **Apply**.

**e. Create the URL Rewrite rule:**

You don't need to write `web.config` by hand. IIS Manager creates it when you save the rule.

1. Click your site under **Sites**.
2. Double-click **URL Rewrite**, then click **Add Rule(s)**.
3. Choose **Blank rule** under **Inbound rules** and click **OK**.
4. Fill in:
   - **Name:** `NodeProxy`
   - **Pattern:** `(.*)`
   - **Action type:** `Rewrite`
   - **Rewrite URL:** `http://localhost:3000/{R:1}`
   - Tick **Stop processing of subsequent rules**
5. Click **Apply**.

If the **NodeProxy** rule is already listed, just check these values.

IIS saves the rule in `web.config` in the site folder. Add that file to the GitHub project, because each deployment replaces the existing copy in the IIS website directory with the one from GitHub.

## 7. Deploy and Check

1. Push a change to GitHub. Jenkins starts the build automatically, and all stages should turn green.
2. Open **http://localhost:8083**. Press **Ctrl+F5** if an old page shows.
3. Open **http://localhost:8083/api/status**. Seeing `hostname` and `timestamp` means IIS is forwarding requests to the Node.js app.

**For later changes:** edit files, then `git add .`, `git commit -m "..."`, `git push`. Jenkins deploys the change automatically.

## Author

**Muqadas Latif** - Data Scientist | DevOps and Cloud Enthusiast
[LinkedIn](https://www.linkedin.com/in/muqadas-latif-data-scientist/) | [GitHub](https://github.com/MuqadasLatif)