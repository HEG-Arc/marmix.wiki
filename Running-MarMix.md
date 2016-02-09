# Running MarMix on M3

    (marmix)marmix@m3:~/repo/marmix$ gunicorn wsgi
    (marmix)marmix@m3:~/repo/marmix$ celery -A config worker -l info -B
