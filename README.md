# MATH 461 — Machine Learning Studio

An offline-first, responsive educational website for the Fall 2026 MATH 461 Machine Learning Website Competition (CASPAM, Bahauddin Zakariya University, Multan).

## Start the website

1. Extract the ZIP archive.
2. Open `index.html` in a modern browser.
3. Choose **19 Modules & Labs** to enter the supplied interactive MATH 461 laboratory.
4. Open **Digital Artifacts**, **Semester Project**, **Assessment**, **Datasets**, and **Python Lab** from the navigation.

No server, API key, paid subscription, or external JavaScript package is required for the core website. Public dataset links open the original providers.

## Website structure

- `index.html` — competition-aligned homepage and deliverables map.
- `course-lab.html` — supplied MATH461 Interactive Lab, retained as the 19-topic interactive course core; a navigation bar links the additional pages.
- `artifacts.html` — five working browser tools: student performance demonstrator, k-Means customer segmentation, OLS house-price estimator, Naive Bayes text classifier, and preprocessing workbench. Includes a three-model comparison experiment.
- `project.html` — end-to-end regression project with CSV upload, training/hold-out evaluation, MAE, RMSE, R², coefficients and an observed/predicted plot.
- `assessment.html` — 30 multiple-choice questions with immediate marking and score feedback, plus viva/numerical prompts.
- `datasets.html` — three documented UCI public dataset sources and responsible-use guidance.
- `python-lab.html` — ten Python / Scikit-learn examples.
- `about.html` — student profile, AI-use declaration, references and submission URL placeholders.
- `data/student_performance_demo_synthetic.csv` — synthetic teaching data; not a real-world dataset.
- `assets/favicon.svg` — site icon.

## Course coverage

The supplied `course-lab.html` contains the 19 revised topics:
1. Introduction to Machine Learning
2. Mathematical Foundations
3. Data Representation
4. Introduction to Scikit-learn
5. Data Acquisition & Web Scraping
6. Data Wrangling & Preprocessing
7. Feature Engineering
8. Model Training & Validation
9. k-Nearest Neighbors
10. Naive Bayes
11. Linear Regression
12. Logistic Regression
13. Support Vector Machines
14. Decision Trees
15. Random Forests
16. Principal Component Analysis
17. Manifold Learning (MDS, Isomap, LLE)
18. k-Means Clustering
19. Face Detection Pipeline

Gaussian Mixture Models (GMM) and Kernel Density Estimation (KDE) are excluded, matching the supplied revised course guide.

## Project data and scientific integrity

The built-in CSV is explicitly synthetic. It is included to make the end-to-end pipeline runnable offline and should not be presented as a real-world dataset. The dataset repository page links to three public UCI sources: Iris, Student Performance and Breast Cancer Wisconsin (Diagnostic). Read provider terms, license and citation guidance before downloading or using any external data.

The student performance artifact uses a transparent illustrative score, not a validated predictive model. The project regression page can accept a CSV with numeric headers `G1,G2,studytime,absences,G3`. Do not upload personal or identifiable student data. The website is an educational prototype, not a production decision system.

## Publish with GitHub Pages

1. Create a public GitHub repository, for example `math461-machine-learning-studio`.
2. Upload all extracted files and folders, preserving their structure.
3. In the repository, open **Settings → Pages**.
4. Select **Deploy from a branch**, choose `main` and `/ (root)`, then save.
5. Wait for the Pages deployment and open the generated public URL.
6. Test every page, chart, button, CSV upload and mobile layout using the public URL.
7. Submit the public website URL and public repository URL to the instructor.

Do not submit a guessed URL: copy the exact URL GitHub Pages provides after deployment.

## Before competition submission — student checklist

- [ ] Replace or confirm student name, roll number and any requested profile details.
- [ ] Add your own public GitHub repository link to the About / submission details.
- [ ] Independently inspect and explain all 19 course modules.
- [ ] Verify at least 10 interactive 2D and 5 interactive 3D views in the course laboratory.
- [ ] Test the available animation, step, reset, parameter and what-if controls.
- [ ] Run all five digital artifacts and the model comparison workbench.
- [ ] Run the semester project on the synthetic sample, then test a properly licensed dataset.
- [ ] Verify all 30 assessment questions and 10 Python examples.
- [ ] Add dataset citations, versions and access dates for any dataset actually used in your final research.
- [ ] Add an AI-use declaration and identify what you personally reviewed, tested, changed and contributed.
- [ ] Test public links, keyboard navigation, phone layout and browser console.
- [ ] Prepare to explain model assumptions, equations, metrics, limitations and failure cases in the viva.

## AI-use and original-contribution declaration template

> AI assistance was used to support initial website scaffolding, interface development and code drafting. I reviewed the supplied course instructions, inspected and tested the website components, and will independently verify the mathematical explanations, computational behavior, dataset provenance and implementation before submission. My original contributions include selecting the presentation and project direction, personalizing the content, testing parameter changes, interpreting results and explaining the methods. This declaration must be updated to reflect the student's actual work; do not claim testing or contributions that have not been completed.

## Credits

- Course and competition requirements: *MATH 461 Machine Learning Website Competition — Student Instructions and Evaluation Rubric*, Fall 2026, CASPAM, Bahauddin Zakariya University, Multan.
- Interactive course foundation: user-supplied `MATH461_Interactive_Lab.html`, retained in `course-lab.html`.
- Public datasets: UCI Machine Learning Repository pages linked in `datasets.html`.
- Algorithms and code examples: educational implementations and Scikit-learn usage patterns; review official documentation and dataset provider terms before formal research use.

## Important scope note

The quantitative minimums in the student guide are judged by correctness and genuine functionality, not by counting labels. This package provides a substantial working foundation, but it does not claim that every competition minimum has been independently audited or that a public deployment has already been completed. The student must run the full checklist, verify each lab live, provide the public repository, and be able to explain and modify the work.
