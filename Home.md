
\documentclass{article}
\usepackage[utf8]{inputenc}
\usepackage[russian]{babel}
\usepackage{graphicx}
\title{Видео}
\author{X-Scientist}
\date{June 2019}

\begin{document}
%http://www.nthuleen.com/teach/grammar.html
\maketitle

\section{Видео 1}

\begin{itemize}
    \item Вектор $\vec{v}$ нь \textbf{эхлэл} болон \textbf{төгсгөлтэй} сум юм. 
    \item Тооллын систем буюу хавтгай дээр хаана ч мөн хаашаа ч хараад байрлаж байж болно.
    \item Сумны байрлалыг олохдоо \textbf{хамгийн түрүүнд үргэлж хэвтээ чиглэл}ийн дагуу \textbf{дараа нь босоо чиглэлийн дагуу} явна. 
    \item $(a,b)$ цэгийг векторын хувьд ихэнх тохиолдолд видеонд үзүүлсэнээр босоо баганан 
    \begin{equation}
\vec{v}=\left( \begin{array}{c}
a \\
b 
\end{array} \right).
\end{equation}
хэлбэртэй бичдэг.
\end{itemize}

\section{Видео 2}
\textbf{Векторыг  дурын тоогоор үржүүлж} болдог бөгөөд тухайн тоогоо $\lambda$ гэж тэмдэглэе.
Жишээ нь: тэгшитгэл 1 дээр өгөгдсөнтэй адил векторыг $\lambda$ дурын тоогоор үржүүлэе. 
\begin{equation}
\vec{v}=\lambda\cdot\left( \begin{array}{c}
a \\
b 
\end{array} \right)=\left( \begin{array}{c}
\lambda\cdot a \\
\lambda\cdot b 
\end{array} \right)
\end{equation}
Хэрэв бидэнд өгөгдсөн векторын х байгуулагч нь $a=1$, у байгуулагч нь $b=2$ гэж өгөгдсөн бөгөөд $\lambda=-1$. Тэгвэл тэгшитгэл 2-ийн дагуу

\begin{equation}
\vec{v}=-1\cdot\left( \begin{array}{c}
1 \\
2 
\end{array} \right)=\left( \begin{array}{c}
-1\cdot 1 \\
-1\cdot 2 
\end{array} \right)=\left( \begin{array}{c}
 -1 \\
-2 
\end{array} \right) 
\end{equation} 
буюу векторын зөвхөн чиглэл нь өөрчлөгдөж байна. Харин $\lambda=2$ үед
\begin{equation}
\vec{v}=2\cdot\left( \begin{array}{c}
1 \\
2 
\end{array} \right)=\left( \begin{array}{c}
2\cdot 1 \\
2\cdot 2 
\end{array} \right)=\left( \begin{array}{c}
 2 \\
4 
\end{array} \right) 
\end{equation}  буюу векторын чиглэл нь хэвээрээ харин 1 дахин урт болсон байна. Үүнээс үзвэл хэрэв $\lambda=\frac{1}{2}$ бол векторын урт нь 1 лахин багасах бөгөөд харин $\lambda=-\frac{1}{2}$ бол векторын урт нь 1 дахин багасах төдийгүй чиглэл нь доор үзүүлсний дагуу өөрчлөгдөнө,
\begin{equation}
\vec{v}=-\frac{1}{2}\cdot\left( \begin{array}{c}
1 \\
2 
\end{array} \right)=\left( \begin{array}{c}
-\frac{1}{2}\cdot 1 \\
-\frac{1}{2}\cdot 2 
\end{array} \right)=\left( \begin{array}{c}
0.5 \\
1 
\end{array} \right). 
\end{equation}
\textbf{Векторуудыг нэмэх} гэдэг нь тухай нэг векторын эхлэлийн цэгээс (буюу зарим
тохиолдолд векторын сүүл гэж нэрлэгдэг) нөгөө векторын сумны үзүүр хүртэл нэмэлт өөр нэг
вектороор холбохыг хэлдэг (видео 2-ыг үзнэ үү). Нэг сумны сүүлийг нөгөө векторын төгсгөлийн цэгтэй холбохын тулд нэг векторыг нь параллелаар шилжүүлдэг буюу математик бичиглэлээр илэрхийлцгээе. Бидэнд 2 вектор өгөгдсөн
\begin{equation}
\vec{v}=\left( \begin{array}{c}
1 \\
2 
\end{array} \right),
\qquad
\vec{w}=\left( \begin{array}{c}
 3 \\
-1 
\end{array} \right)
\end{equation}
бөгөөд нийлбэр векторыг нь $\vec{u}=\vec{v}+\vec{w}$ гэж тэмдэглэе. Тэгвэл

\begin{equation}
\vec{u}=\vec{v}+\vec{w}=\left( \begin{array}{c}
1 \\
2 
\end{array} \right)+
\left( \begin{array}{c}
 3 \\
-1 
\end{array} \right)=
\left( \begin{array}{c}
4 \\
1 
\end{array} \right).
\end{equation} Векторыг нэмэхдээ харгалзах х болон у байгуулагчуудыг нь хооронд нь харгалзуулан нэмдэг. Дээрх
үр дүнгээс үзвэл нийлбэр вектор $\vec{u}$ нь х байгуулагч дагуу 4 харин у байгуулагчийн
дагуу 1 дээр байна.



\end{document}