# Naukri Web Automation Framework

---

## **Project Overview**

The **QA Automation Team** is tasked with creating a **custom-built Selenium automation framework** from scratch for the **Naukri.com web application**.  

The framework is designed to be:  
- **Reusable**  
- **Maintainable**  
- **Scalable**  

It will handle:  
- Future **test case additions**  
- **Environment changes**  
- **CI/CD pipeline integration**  

This framework will serve as a **standard reusable base** for future web automation projects.

---

## **Business Need**

Currently, testing on Naukri.com is **manual**, causing:  
- **Increased test execution time**  
- **Repeated manual effort** for regression cycles  
- **Lack of consistent test reports and traceability**

The automation framework will:  
- **Reduce manual effort**  
- Enable **quick regression testing**  
- Generate **detailed, shareable reports**  
- Support **Jenkins integration** for CI/CD pipelines

---

## **Automation Scope**

**Focus:** UI/Web automation (API automation will be handled later)

### **In-Scope Functional Areas:**

**Login Module**  
- Validate login with **valid and invalid credentials**  
- Handle **popups and alerts**  
- Verify **dashboard navigation** after login  

**Profile Management**  
- Navigate to **“View Profile”** page  
- Verify **personal & professional details visibility**  
- Automate **“Upload Resume”**  
- Validate **success messages** after updates  

**Job Search**  
- Search for a job using **keywords**  
- Apply **filters** (experience, location, salary)  
- Verify **job results**  

**Job Details & Apply**  
- Click on a job from the list  
- Validate **Job Details page** contents  
- Verify **“Apply” button** visibility  

**Logout**  
- Logout successfully  
- Verify **redirect to login/home page**

---

## **Framework Requirements**

- **Language:** Java (latest stable version)  
- **Automation Tool:** Selenium WebDriver  
- **Frameworks:** TestNG + Cucumber (BDD)  
- **Design Pattern:** Page Object Model (POM) / Page Factory  
- **Build Tool:** Maven  
- **Browser Support:** Chrome, Firefox, Edge  
- **Driver Management:** WebDriverManager  
- **Reporting:** Extent Reports / Allure Reports  
- **Logging:** Log4j2  
- **Data Handling:** Excel (Apache POI)  
- **Config Handling:** `config.properties`  
- **Parallel Execution:** TestNG XML suite  
- **CI/CD:** Jenkins integration  
- **Retry Logic:** TestNG Retry Analyzer  
- **Screenshots:** On failure + on-demand  
- **Reusable Utilities:** Waits, Actions, Dropdowns, Alerts, ExcelReader, ConfigReader, etc.  

---

## **Framework Structure**
NaukriAutomationFramework/
├── src/main/java
│ ├── base/
│ │ └── BaseClass.java
│ ├── pages/
│ │ ├── LoginPage.java
│ │ ├── ProfilePage.java
│ │ ├── JobSearchPage.java
│ │ └── LogoutPage.java
│ ├── utils/
│ │ ├── ConfigReader.java
│ │ ├── WaitUtils.java
│ │ ├── ExcelReader.java
│ │ ├── ScreenshotUtils.java
│ │ ├── LogUtils.java
│ │ └── ReusableActions.java
│ └── constants/
│ └── FrameworkConstants.java
├── src/test/java
│ ├── stepDefinitions/
│ ├── runners/
│ └── features/
├── testng.xml
├── pom.xml
├── config.properties
├── log4j2.xml
└── README.md


---

## **Reporting & Logs**

- Generate **HTML reports** after every test run  
- Include **Pass/Fail/Skip status**, **screenshots**, **start/end time**, and **exception stack traces**  
- Logs stored under **logs/** directory

---

## **CI/CD Integration**

- Pull code from **GitHub**  
- Trigger **automatic test execution** on build  
- Publish **HTML reports** as post-build artifacts

---

## **Success Criteria**

The framework will be considered successful if:  
- All modules (**Login → Profile → Job Search → Logout**) are automated end-to-end  
- **Reports and logs** are properly generated  
- Tests can be **triggered from Jenkins**  
- Framework is **modular, reusable, and maintainable**  

---

## **Project Author**
**Vasanth** – Automation Test Engineer  


