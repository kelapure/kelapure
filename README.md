I build tests that show whether AI-converted code behaves like the original.

- [LegacyBench](https://www.rohitkelapure.com/legacybench/index.html) tests six frontier models from three labs on converting CMS Medicare COBOL to Java 17, graded against compiled GnuCOBOL to the cent. All six matched 60 of 60 hidden claims on the 41.9K-line OPPS program, yet blind reviewers scored their code from 3.33 to 9.00 out of 10. The code, raw logs and replication kit are in [kelapure/legacybench](https://github.com/kelapure/legacybench).
- [longdecode-eval](https://github.com/kelapure/longdecode-eval) tests what happens when a 22-module legacy rewrite needs more output than one model turn allows. It tracks token use, dollar cost and correctness for three models, one run each, on a synthetic codebase.
- [clinical-diagnosis-engine](https://github.com/kelapure/clinical-diagnosis-engine) encodes diagnostic criteria for sepsis, acute CHF, pneumonia and acute tubular necrosis as YAML rules, then checks them against a patient's vitals, labs and medications.

My older Java and Cloud Foundry repos, from 2010 to 2019, are under Repositories.

More at [rohitkelapure.com](https://www.rohitkelapure.com).






