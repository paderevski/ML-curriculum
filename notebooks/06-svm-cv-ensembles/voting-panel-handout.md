---
title: "Star or Planet? A Voting Panel"
geometry: margin=0.9in
header-includes:
  - \usepackage{booktabs}
  - \usepackage{array}
  - \pagenumbering{gobble}
---

Name: \underline{\hspace{3in}} \hfill Date: \underline{\hspace{1.2in}}

Open the **voting panel** widget from the unit 6 page. Leave **$\Sigma$ Show the math** turned off until question 4 tells you to turn it on.

**1. Guess first.** Each astronomer is right 60% of the time, and each one works alone. Before you touch anything, write down your best guesses.

- A panel of 9 votes, and the majority wins. How often is the panel right? \hfill \underline{\hspace{0.7in}}`\,\%`{=latex}
- How many astronomers would the panel need to be right 90% of the time? \hfill \underline{\hspace{0.7in}}`\phantom{\,\%}`{=latex}

**2. Collect some data.** Set the panel size and press **Run 100 photos** twice for each size in the table. Record the average of your two runs.

\begin{center}
\renewcommand{\arraystretch}{2}
\begin{tabular}{l|>{\centering}p{0.9in}|>{\centering}p{0.9in}|>{\centering}p{0.9in}|>{\centering\arraybackslash}p{0.9in}}
Astronomers & 1 & 9 & 25 & 51 \\
\hline
Panel right (\%) & & & & \\
\end{tabular}
\end{center}

**3. How many does it take?** Use the slider and a few more runs to find the smallest panel that is right about 90% of the time. The runs are noisy, so give your best estimate: \underline{\hspace{0.8in}}

**4. Check your answers.** Now turn on **$\Sigma$ Show the math**. What is the exact answer for a panel of 9, and how many astronomers does it really take to reach 90%? Which of your guesses from question 1 was furthest from the truth?

\vspace{0.9in}

**5. Better and worse astronomers.** Change the **Each astronomer is right** slider. Answer in a sentence each, and set the slider back to 60% when you're done.

(a) If each astronomer is right 70% of the time, how many do you need to reach 90%?

\vspace{0.6in}

(b) If each astronomer is right only 45% of the time, what happens to the panel as it gets bigger?

\newpage

**6. What if they copy each other?** So far every astronomer has worked alone. Now set **Copies the leader** to 30%, which means each astronomer skips the photo 30% of the time and copies the first astronomer's answer. Run a small panel (5) and a big panel (51) a few times each.

(a) How do your results compare with your table from question 2?

\vspace{0.9in}

(b) Then set copying to 100%. How good is the panel now, at any size?

\vspace{0.7in}

**7. Why does independence matter?** In two or three sentences, explain why the panel does so much better when every astronomer works alone than when they copy each other. Think about what happens to the mistakes in each case.

\vspace{1.6in}

**8. How does this apply to ML models?** An ensemble is a panel of models that vote. If you trained the same decision tree on the same data 100 times, you would get 100 identical trees. Which slider setting would that be like? What could you change about how each model is trained so that their mistakes are more independent?

\vspace{1in}
