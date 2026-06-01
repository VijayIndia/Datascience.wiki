
Software Name|Version
--|--
Python| 3.11
Anaconda|24.1.2 (Running in Conda base version)

**Python Commands:**

python command | Usage
--|--
pyenv versions | List all Python Env Versions
pyenv activate superset | superset is an Virtual Env name here


**Following Packages Installed:**

curl -O https://repo.anaconda.com/archive/Anaconda3-2024.02-1-MacOSX-arm64.sh (Installing Conda)<br>
conda install plotly (Installing Plotly in Conda)<br>
conda install gensim<br>
conda install python-graphviz - Its used to Visualize Graph Tree, dask dataframe tree,DL models etc <br>
pip3 install distance<br>
conda install -c conda-forge fuzzywuzzy - Its helpful to validate matching strings<br>
conda install conda-forge::imbalanced-learn<br>
conda install main::spacy - Useful for NLP task<br>
!python -m spacy download en_core_web_sm<br>
conda install main::folium - This is used to display maps<br>
pip3 install tensorflow-macos - Its used CPU for Deep Learning<br>
~~pip3 install tensorflow-metal - Its used for GPU Deep Learning~~<br>
conda install keras <br>
conda install conda-forge::prettytable<br>
conda install conda-forge::xgboost<br>
conda install conda-forge::gpxpy<br>
conda install conda-forge::nltk<br>
import nltk<br> nltk.download('stopwords')<br>
conda install conda-forge::scikit-multilearn<br>
pip3 install arff<br>
conda install conda-forge::scikit-surprise<br>
conda install stellargraph::stellargraph - Not able to Install it as its not supported in Python 3.11 version <br>
conda install main::tensorboard - To Visualize Logs of Tensorflow (This didnt work as expected as we are using TF2 whereas Instructor is using TF1) <br>
