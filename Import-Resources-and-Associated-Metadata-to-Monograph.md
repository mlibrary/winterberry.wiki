The resources can be imported within the monograph by the following steps:
* Log into host _bulleit-1_.
* `cd /hydra/heliotrope-production/current`.
* `sudo -u heliotrope-production RAILS_ENV=production bundle exec script/import -m <monograph_noid> -d /mnt/umptmm/<publisher>/<ebook_isbn>_<author_last_name>/resources/`
    ```
    monograph_node    Monograph NOID
    publisher         Publisher name, e.g. UMP for michigan
    ebook_isbn        Ebook ISBN
    author_last_name  Author last name    
    ```