---
layout: default
title: News Archive
description: Archive of news, talks, and activities by Andreas Mang.
---

Past news, by year. For upcoming events and the latest news, see the [home page](/).

{% comment %} Past items of _data/news.yml (2026 on), one fold per year, newest
year open; 2025 and earlier are written out below. {% endcomment %}
{% assign today = site.time | date: "%Y-%m-%d" %}
{% assign past_news = site.data.news | sort: "date" | reverse %}
{% assign fold_year = "" %}
{% for item in past_news %}{% assign item_day = item.date | date: "%Y-%m-%d" %}{% if item_day < today %}{% assign item_year = item.date | date: "%Y" %}{% if item_year != fold_year %}{% if fold_year != "" %}</ul>
</details>
{% endif %}<details{% if fold_year == "" %} open{% endif %}>
<summary><strong>{{ item_year }}</strong></summary>
<ul>
{% assign fold_year = item_year %}{% endif %}<li>{{ item.text }}.</li>
{% endif %}{% endfor %}{% if fold_year != "" %}</ul>
</details>
{% endif %}

<details markdown="1">
<summary><strong>2025</strong></summary>

- Co-organized (with L. Cappanera, Y. He, and M. Wang) the CBMS Conference "Research at the Interface of Applied Mathematics and Machine Learning" (NSF Award DMS-2430460), University of Houston, December 8&ndash;12, 2025.
- Attended the IMSI workshop "Optimal Control and Decision Making Under Uncertainty for Digital Twins" in Chicago, IL, October 27&ndash;31, 2025.
- Co-organized (with E. Hartman and N. Charon (UHouston)) a mini-symposium on "Recent Advances in High-Dimensional and Geometric Data Analysis" at the 2025 SIAM TX-LA Annual Meeting in Austin, TX, September 26&ndash;28, 2025.
- Jannatul Chhoa successfully defended her dissertation in August 2025.
- Co-organized CHAMELEON summer school at the University of Houston, TX, August 11&ndash;15, 2025.
- Attended SIAM AN25 in Montreal, Quebec, Canada, July 28&ndash;August 1, 2025.
- Co-organized (with A. K. Saibaba (NCState)) a mini-symposium on "Data- and Model-driven Approaches for Inverse Problems" at SIAM AN25 in Montreal.
- Attended ICCOPT in Los Angeles, CA, July 19&ndash;24, 2025.
- Participated in the "Inverse Methods for Complex Systems under Uncertainty ASCR Workshop" sponsored by the U.S. DOE, Washington, DC, June 10&ndash;12, 2025.
- Presented work at the TAMIDS SciML Summer School at Texas A&M, May 12&ndash;16, 2025.
- Attended the NSF Computational Mathematics Meeting at the University of Utah, May 8&ndash;9, 2025.
- Co-organized (with J. Rudi and I.-G. Farcas) a mini-symposium at SIAM CSE25 in Fort Worth, TX, March 3&ndash;7, 2025.
- Presented research at DTE & AICOMAS in Paris, France, February 17&ndash;21, 2025.

</details>

<details markdown="1">
<summary><strong>2024</strong></summary>

- Co-organized a mini-symposium (with M. Chung (Emory)) at SIAM MDS24, Atlanta, GA, October 21&ndash;25, 2024.
- Co-organized a mini-symposium (with D. Onofrei (UHouston)) at SIAM TX-LA, Baylor University, Waco, TX, October 11&ndash;13, 2024.
- Presented research at MOPTA at Lehigh University, Bethlehem, PA, August 14&ndash;16, 2024.
- Presented research at the INFORMS Optimization Society Conference at Rice University, Houston, TX.
- Co-organized (with A. Arnold (WPI)) a mini-symposium at CMBE, George Mason University, Arlington, VA.
- Co-organized (with J. Modersitzki (ULuebeck) and J. Lellmann (ULuebeck)) a mini-symposium at SIAM IS, Atlanta, GA.
- Co-organized (with E. Newman (Emory) and S. Gamble (NREL)) a mini-symposium at SIAM IS, Atlanta, GA.
- Presented work on CLAIRE at SIAM UQ24, Trieste, IT, February 27&ndash;March 1, 2024.
- Co-organized (with A. Arnold (WPI)) a mini-symposium at SIAM UQ24, Trieste, IT.
- Organized a SIAM Minisymposium at JMM24, San Francisco, January 3&ndash;6, 2024.

</details>

<details markdown="1">
<summary><strong>2023</strong></summary>

- Jae Youn Kim successfully defended her doctoral dissertation in August 2023.
- German Villalobos successfully defended his doctoral dissertation in December 2023.
- Received the Award for Excellence in Research, Scholarship and Creative Activity from the Division of Research at the University of Houston.
- Co-organized (with G. Biros, B. H. Menze, and M. Schulte) the Dagstuhl Seminar on inverse biophysical modeling and machine learning in personalized oncology, January 8&ndash;13, 2023.
- Co-organized (with J. Rudi and T. Bui-Thanh) a mini-symposium at the SIAM Conference on Computational Science and Engineering, Amsterdam, the Netherlands.
- Co-organized (with G. Biros) a mini-symposium at the SIAM Conference on Optimization, Seattle, Washington.
- Co-organized (with A. Mamonov and D. Onofrei) a mini-symposium at the SIAM Texas-Louisiana Annual Meeting, Lafayette, Louisiana, November 3&ndash;5, 2023.
- Gave an invited colloquium at Virginia Tech, Blacksburg, Virginia.
- Gave an invited talk at Texas A&M University, College Station, Texas.
- Gave an invited talk at the University of Kansas, Lawrence, Kansas.
- Gave an invited colloquium at the University of Puerto Rico at Mayagüez.
- Gave an invited talk at the National Institute of Standards and Technology, Boulder, Colorado.
- Participated in a workshop on learning for inverse problems at the Istituto Nazionale di Alta Matematica, Rome, Italy, June 5&ndash;9, 2023.
- Participated in a workshop on model- and data-driven methods in medical imaging at the Banff International Research Station, British Columbia, Canada, June 25&ndash;30, 2023.
- Attended the 17th United States National Congress on Computational Mechanics, Albuquerque, New Mexico, July 23&ndash;27, 2023.
- Attended a workshop on mathematical opportunities in digital twins at George Mason University, Fairfax, Virginia, December 11&ndash;13, 2023.

</details>

<details markdown="1">
<summary><strong>2022</strong></summary>

- Received the National Science Foundation CAREER Award (grant number DMS-2145845).
- Received the Junior Faculty Award for Excellence in Research from the College of Natural Sciences and Mathematics at the University of Houston.
- Book review selected as a Featured Review in SIAM Review (Volume 64, Number 2, 2022).
- Member of the organizing committee of the SIAM Texas-Louisiana Annual Meeting at the University of Houston, November 4&ndash;6, 2022.
- Co-organized (with A. Mamonov and D. Onofrei) a mini-symposium at the SIAM Texas-Louisiana Annual Meeting, University of Houston.
- Co-organized (with D. Labate) a mini-symposium at the SIAM Conference on Mathematics of Data Science, San Diego, California.
- Co-organized (with T. Bui-Thanh) a mini-symposium at the World Congress on Computational Mechanics, Yokohama, Japan.
- Co-organized (with G. Biros and M. Schulte) a mini-symposium on optimization, learning, and modeling in medical imaging at the SIAM Conference on Imaging Science, Berlin, Germany.
- Co-organized (with N. Charon) a mini-symposium on shape matching and morphometry at the SIAM Conference on Imaging Science, Berlin, Germany.
- Presented work at the SIAM Conference on Mathematics of Data Science, San Diego, California.
- Gave an invited talk at George Mason University, Fairfax, Virginia.
- Presented work at the Copper Mountain Conference on Iterative Methods (held virtually), April 4&ndash;8, 2022.

</details>

<details markdown="1">
<summary><strong>2021</strong></summary>

- Co-organized (with G. Biros) a mini-symposium at the SIAM Conference on Optimization (held virtually).
- Co-organized (with H. Goh and T. Bui-Thanh) a mini-symposium at the SIAM Conference on Computational Science and Engineering (held virtually).
- Presented work at the SIAM Annual Meeting (held virtually).
- Presented work at the SIAM Conference on Optimization (held virtually).
- Presented work at the SIAM Conference on Computational Science and Engineering (held virtually).
- Presented work at the Joint Mathematics Meetings (held virtually).
- Gave an invited talk at the Oden Institute, University of Texas at Austin (held virtually).

</details>

<details markdown="1">
<summary><strong>2020</strong></summary>

- Saeed Sarmadi successfully defended his doctoral dissertation (co-advised with R. Azencott) in December 2020.
- Co-organized (with S. Subramanian) a mini-symposium at the SIAM Texas-Louisiana Sectional Meeting (held virtually).
- Co-organized (with D. Labate) a mini-symposium at the SIAM Conference on Mathematics of Data Science (held virtually).
- Presented work at the SIAM Texas-Louisiana Sectional Meeting (held virtually).
- Presented work at the SIAM Conference on Imaging Science (held virtually).
- Presented work at the SIAM Conference on Mathematics of Data Science (held virtually).

</details>

<details markdown="1">
<summary><strong>2019</strong></summary>

- Co-organized (with T. Bui-Thanh) a mini-symposium at the SIAM Texas-Louisiana Sectional Meeting, Southern Methodist University, Dallas, Texas.
- Co-organized (with J. Herring) a mini-symposium at the International Congress on Industrial and Applied Mathematics, Valencia, Spain.
- Co-organized (with J. Herring) a mini-symposium at the Applied Inverse Problems Conference, Saint-Martin-d'Hères, France.
- Co-organized (with J. Herring and G. Biros) a mini-symposium at the SIAM Conference on Computational Science and Engineering, Spokane, Washington.
- Gave an invited colloquium at the University of Twente, Enschede, the Netherlands.
- Gave an invited talk at the École Normale Supérieure Paris-Saclay, Cachan, France.
- Presented work at the Annual Meeting of the Society for Neuro-Oncology, Phoenix, Arizona.
- Presented work at the American Mathematical Society Fall Central Sectional Meeting, Madison, Wisconsin.
- Presented work at the International Congress on Industrial and Applied Mathematics, Valencia, Spain.
- Presented work at the Applied Inverse Problems Conference, Grenoble, France.
- Presented work at a workshop at the Conference on Neural Information Processing Systems.

</details>

<details markdown="1">
<summary><strong>2018</strong></summary>

- Brenda Gonzalez received the Summer Undergraduate Research Fellowship.
- Co-organized (with G. Biros) a mini-symposium at the SIAM Conference on Imaging Science, Bologna, Italy.
- Presented work at the SIAM Annual Meeting, Portland, Oregon.
- Presented work at the International Workshop on Parallel Matrix Algorithms and Applications, ETH Zürich, Switzerland.
- Presented work at the SIAM Conference on Imaging Science, Bologna, Italy.
- Gave an invited colloquium at Rice University, Houston, Texas.
- Visited the University of Stuttgart and gave an invited talk, June 11&ndash;22, 2018.

</details>

<details markdown="1">
<summary><strong>2017</strong></summary>

- Amir Gholami won the Best Student Paper Award at the International Conference for High Performance Computing (SC17), Denver, Colorado.
- Work featured on the Texas Advanced Computing Center website.
- Co-organized (with G. Biros) a mini-symposium at the SIAM Conference on Computational Science and Engineering, Atlanta, Georgia.
- Presented work at the 14th United States National Congress on Computational Mechanics, Montréal, Québec, Canada.
- Presented work at the Applied Inverse Problems Conference, Hangzhou, China.
- Presented work at the SIAM Conference on Computational Science and Engineering, Atlanta, Georgia.

</details>

<details markdown="1">
<summary><strong>2016</strong></summary>

- Co-organized (with G. Biros) a mini-symposium at the SIAM Conference on Imaging Science, Albuquerque, New Mexico.
- Presented work at the International Conference for High Performance Computing (SC16), Salt Lake City, Utah.
- Presented work at the SIAM Conference on Imaging Science, Albuquerque, New Mexico.
- Presented work at the SIAM Conference on Uncertainty Quantification, Lausanne, Switzerland.
- Gave an invited talk at Emory University, Atlanta, Georgia.

</details>

<details markdown="1">
<summary><strong>2015</strong></summary>

- Co-organized (with G. Biros) a mini-symposium at the SIAM Conference on Computational Science and Engineering, Salt Lake City, Utah.
- Participated in the IdeaLab at the Institute for Computational and Experimental Research in Mathematics, Brown University, Providence, Rhode Island.
- Presented work at the SIAM Conference on Computational Science and Engineering, Salt Lake City, Utah.
- Presented work at a workshop on numerical methods for optimal control and inverse problems at the Technical University of Munich, Germany.
- Gave an invited lecture at the Technical University of Munich, Germany.
- Attended the International Conference for High Performance Computing (SC15), Austin, Texas.

</details>

<details markdown="1">
<summary><strong>2014</strong></summary>

- Gave an invited talk at the University of Lübeck, Germany, December 2014.
- Gave a talk at the Department of Germanic Studies, University of Texas at Austin.
- Gave a talk in the DiaMonD seminar at the University of Texas at Austin.
- Attended the DiaMonD All-Hands Meeting at the Massachusetts Institute of Technology, Cambridge, Massachusetts, November 12&ndash;14, 2014.

</details>
