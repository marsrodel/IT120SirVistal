(Main)
mkdir Maraon_IT120_Act1
cd Maraon_IT120_Act1
git init
touch Profie.txt
touch Education.txt
touch Background.txt
touch Readme.txt
touch Test.py
git add .
git status
git commit -m "Add required files"
git status
git add .
git status
git commit -m "Update all the file with required ammends."
git status
git branch Maraon_B1
git branch Maraon_B2
git branch Maraon_B3
git branch Maraon_B4
git branch
git checkout Maraon_B1
(Branch 1)
git status
git add --all
git status
git commit -m "Add ammends in Profile.txt and update Readme.txt"
git status
git checkout Maraon_B2
(Branch 2)
git checkout Maraon_B1 -- Readme.txt
git status
git add --all
git status
git commit -m "Add ammends in Education.txt and update Readme.txt"
git status
git checkout Maraon_B3
(Branch 3)
git checkout Maraon_B2 -- Readme.txt
git status
git rm Test.py
git status
git add --all
git status
git commit -m "Add ammends in Background.txt, update Readme.txt, remove Test.py"
git status
git checkout Maraon_B4
(Branch 4)
git checkout Maraon_B3 -- Readme.txt
git rm Test.py
git status
git add --all
git status
git commit -m "Update Readme.txt and remove Test.py"
git checkout main