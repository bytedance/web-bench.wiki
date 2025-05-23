# Calibrate Project
Use rush eval to Calibrate a project. That is, check for design issues in the project: 

1. tasks.jsonl issues, such as ambiguous descriptions, vulnerabilities, or obvious conflicts with test cases. 
2. test/ cases issues, such as not rigorous enough or too strict.

The current path is `/path/to/projects/dom`.

1. rush eval with 'config.json5'.
```
{  
  projects: ['@web-bench/selector'],
  models: ['claude-3-5-sonnet-20241022'],
}
```
```
2. IF: task-20 passed, end\\
3. ELSE: use eval project files to replace 'src/':\\
\begin{lstlisting}[style=bash]
mv src src-20 # your manual codes
cp -r eval/eval-2024xx/claude-3-5-xx/task-5-2 src
```
4. IF: Modify 'src/' or test/ codes\\
\indent 1. IF: All tests passed in 'src/' and src-20/\\
\indent 2. THEN: rush eval with new config.json5\\
\begin{lstlisting}[style=js]
  {
    projects: ['@web-bench/selector'],
    models: ['claude-3-5-sonnet-20241022'],
    startTask: 'task-6',
  }
```
  3. goto Step-2
5. IF: Modify tasks.jsonl, task-n is the smallest index of modified tasks\\
\indent 1. THEN:  use successful task-{n-1} eval project files to replace 'src/':\\
\begin{lstlisting}[style=bash]
  rm -rf src
  cp -r eval/eval-2024xx/claude-3-5-xx/task-{n-1} src
```
\ \  2. THEN:rush eval with new config.json5\\
\begin{lstlisting}[style=js]
  {
    packageNames: ['@web-bench/selector'],
    models: ['claude-3-5-sonnet-20241022'],
    startTask: 'task-n',
  }
```
\ \  3. goto Step 2\\
6. Create a doc from template \ref{appendix:d-template}.

% ==== SUB-SECTION ====
\subsection{Template}
\label{appendix:d-template}

Calibrate with 'claude-3-5-sonnet-20241022':\\
\includegraphics[width=1\linewidth]{images/calibrate-template}