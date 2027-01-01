.. _installation:

Installation
============

.. currentmodule:: flask_restful

Install Flask-RESTful with ``pip`` ::

    pip install flask-restful


The development version can be downloaded from `its page at GitHub
<https://github.com/flask-restful/flask-restful>`_. ::

    git clone https://github.com/flask-restful/flask-restful.git
    cd flask-restful
    python setup.py develop


Flask-RESTful has the following dependencies (which will be automatically
installed if you use ``pip``):


* `Flask <http://flask.pocoo.org>`_ version 0.10 or greater

The package metadata currently advertises Python 2.7 and Python 3.4 through 3.8.
Flask-RESTful does not declare a ``python_requires`` constraint, so check the
Python versions supported by the Flask release you install before choosing an
environment. Newer Flask releases may require a newer Python version than the
list above.
