Subject: guidance for R convey package to implement your measures of income concentration

Dr. Osier,

We are three statistical programmers who have published free, open source software[1] that attempts to implement your recommended complex sample survey calculations on measures of income inequality[2].  We have released an experimental version 0.1 of our software, but we would like to replicate each of your published estimates precisely using the EU-SILC microdata before upgrading the software version to a stable 1.0 release.

Our software provides straightforward computation of measures of poverty, income inequality, and income concentration using the framework of the R survey package.  Each of the main functions work seamlessly with `svydesign` and `svrepdesign` objects created by the R survey package[3].  We have implemented svygini (gini coefficient), svyatk (atkinson index), svyarpt (at-risk-of-poverty threshold), and more than a dozen others.  The integration with the R survey package provides far easier usage than standalone alternatives like the R vardpoor package[4], because the user does not need to re-specify the complex design information for each call.  Our software will eventually work in a consistent manner on each of the publicly available microdata sets showcased at asdfree.com[5].

We intend to submit an official project proposal[6] by collaborating with a former professor at Southhampton University (an authorized institution) in the near future in order to gain access to the EU-SILC microdata and test our software for bugs and mistakes.

**We are writing you to inquire about which income variables we will need to replicate your work, and also if you have any comments about our plan of action.  We need to fill out the research proposal application form. In item 3.3, we will need to describe which variable groups, reference years, and target populations will be used.  Could you clarify which variables we would need to request in our application, in order to replicate your published estimates?**

Thank you for your contribution to inequality statistics!

- Djalma Pessoa, Anthony Damico, and Guilherme Jacob


[1] https://cran.r-project.org/web/packages/convey/index.html

[2] https://ojs.ub.uni-konstanz.de/srm/article/view/369/3494

[3] http://r-survey.r-forge.r-project.org/survey/

[4] https://github.com/CSBLatvia/vardpoor/

[5] https://github.com/ajdamico/asdfree

[6] http://ec.europa.eu/eurostat/documents/203647/771732/How_to_apply_for_microdata_access.pdf
