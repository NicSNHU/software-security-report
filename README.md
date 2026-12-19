# software-security-report

This repository contains the completed Artemis Financial Practices for Secure Software for CS 305

## Portfolio Questions

### Briefly summarize your client, Artemis Financial, and its software requirements. Who was the client? What issues did the company want you to address?

- Artemis Financial is a company that handles sensitive customer information such as financial records and retirement plans. They needed stronger protection for that data as well as for the communications between applications and its users. The main goal was to improve the security of their software so customer information stays protected.


### What did you do well when you found your client's software security vulnerabilities? Why is it important to code securely? What value does software security add to a company's overall well-being?

- I identified areas that needed stronger protection and applied practical fixes such as hashing for data integrity and HTTPS with a certificate for secure communication. Coding securely matters because it reduces the risk of sensitive information being accessed or changed by someone who shouldn't have it. For a company, good security helps protect customer trust, lowers the risk of data problems and supports the overall reliability of the business.


### What part of the vulnerability assessment was challenging or helpful to you?

- Running the dependency check correctly was challenging at first, but now seems simple and is especially useful. It showed how issues from not only your direct dependencies, but the dependencies of your dependencies (transitive dependencies) may arise with vulnerabilities, even when the code you implement looks fine. Seeing the actual report made the importance of checking third-party components clearer.


### How did you increase layers of security? In the future, what would you use to assess vulnerabilities and decide which mitigation techniques to use?

- I added several layers: SHA-256 hashing to verify data had not been changed, a self-signed certificate, HTTPS so the communication between the browser and the server was encrypted. In the future I would continue to use tools such as the OWASP Dependency-Check to scan for known problems in libraries, review the code for common security issues, and choose fixes based on how serious the risk is and how practical the solution is for the project.


### How did you make certain the code and software application were functional and secure? After refactoring the code, how did you check to see whether you intoduced new vulnerabilities?

- I ran the application and confirmed the hash endpoint produced matching checksums and that the site loaded over HTTPS. After making the changes I also ran the dependency-check tool again and reviewed code to ensure the updates did not create new problems.


### What resources, tools, or coding practices did you use that might be helpful in future assignments or tasks?

- I used the Java MessageDigest class SHA-256 hashing by Oracle, keytool to create and export a certificate after creating a keystore and key, HTTPS configuration in a Spring Boot application, and the OWASP Dependency-Check Maven plugin. Practices that helped included keeping security steps organized, verifying results after changes, and checking both the code I wrote and the libraries the project depends on. 


### Employers sometimes ask for examples of work that you have successfully completed to show your skills, knowledge, and experience. What might you show future employers from this assignment?

- I would show the completed security report including the screen shots of the working hash verification and the HTTPS certificate, and the dependency-check results. Together they demonstrate that I can identify security needs, apply practical protections, test that the changes work, and document processes clearly. 


