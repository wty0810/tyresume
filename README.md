\documentclass[a4paper,10pt]{article}

% -------------------- Packages --------------------
\usepackage{geometry}
\geometry{left=1.6cm,right=1.6cm,top=1.6cm,bottom=1.6cm}

\usepackage[hidelinks]{hyperref}
\usepackage{parskip}
\usepackage{enumitem}
\usepackage{titlesec}
\usepackage{xcolor}
\usepackage{graphicx}
\usepackage{wrapfig}
\usepackage{tikz}

% -------------------- Styling --------------------
\renewcommand{\familydefault}{\sfdefault}

\titleformat{\section}
  {\large\bfseries}
  {}
  {0em}
  {}
  [\titlerule]

\titlespacing{\section}{0pt}{1em}{0.6em}

\setlist[itemize]{leftmargin=*, itemsep=2pt, topsep=2pt}

% -------------------- Circular Photo Command --------------------
\newcommand{\profilepic}{
\begin{tikzpicture}
  \clip (0,0) circle (1.6cm);
  \node at (0,0) {\includegraphics[width=3.2cm]{profile.jpg}};
\end{tikzpicture}
}

% -------------------- Document --------------------
\begin{document}

% -------------------- Header --------------------
\begin{wrapfigure}{l}{3.6cm}
\vspace{-10pt}
\profilepic
\end{wrapfigure}

{\LARGE \textbf{Wong Thong Yan}} \\[4pt]
Kuala Lumpur, Malaysia \\
\href{mailto:owl070810@gmail.com}{owl070810@gmail.com}

\vspace{0.8cm}

% -------------------- Profile --------------------
\section*{Profile}
Motivated 2025 high school graduate with a background in arts and commerce. 
Possesses strong teamwork, communication, and analytical problem-solving skills.
Experienced with basic design and video editing tools and eager to grow professionally in a creative or business-oriented environment.

% -------------------- Education --------------------
\section*{Education}
\textbf{Chong Hwa (Private) High School} \hfill Kuala Lumpur, Malaysia \\
UEC Senior Holder — Arts \& Commerce Stream \hfill \textit{Graduated 2025}

% -------------------- Awards --------------------
\section*{Awards \& Achievements}
\begin{itemize}
  \item Third Place — Current Affairs Common Sense Competition (2023)
\end{itemize}

% -------------------- Skills --------------------
\section*{Technical Skills}
\begin{itemize}
  \item Design Tools: Adobe Photoshop, Canva
  \item Video Editing: CapCut
\end{itemize}

\section*{Core Competencies}
\begin{itemize}
  \item Strong teamwork and collaboration abilities
  \item Effective communication skills
  \item Analytical problem-solving approach
  \item Hardworking and responsible
\end{itemize}

% -------------------- Languages --------------------
\section*{Languages}
\begin{itemize}
  \item Mandarin — Native
  \item Cantonese — Proficient
  \item English — Proficient
\end{itemize}

\end{document}
