# Marchev_proj

Проект за откриване на необичайни червени кръвни клетки с конволюционен автокодировчик, обучен само върху здрави клетки.

Подробният отчет е в [docs/Project_Documentation.docx](docs/Project_Documentation.docx) (Word съвместим формат). Notebook-ът съдържа кода и изпълнимия анализ.

## Бърз старт: уеб приложението

Готовото приложение не изисква първо да изпълнявате notebook-а. Отворете PowerShell в тази папка и изпълнете:

```powershell
python -m http.server 8000 --directory webapp
```

След това отворете http://localhost:8000. Оставете прозореца отворен, докато използвате приложението. Спрете сървъра с Ctrl+C. Използвайте HTTP сървъра, защото браузърът може да блокира модела при директно отваряне чрез file://.

## Стартиране на notebook-а

Изисква се Python 3.10, 3.11 или 3.12. В PowerShell, от основната папка:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install "tensorflow>=2.16" pandas scikit-learn matplotlib openpyxl pillow ipykernel jupyterlab pydot
.\.venv\Scripts\python.exe -m jupyter lab
```

В JupyterLab отворете `kazus_7_malaria_anomaly_detection.ipynb` и изпълнете клетките отгоре надолу. При липса на локални данни notebook-ът ги изтегля от NIH/NLM; първото изпълнение изисква интернет и около 350 MB. Обучението може да отнеме няколко минути или повече според процесора/GPU.

## Обновяване на модела в приложението

Notebook-ът експортира модела в `malaria_anomaly_detection/web/`, но не създава и не променя `webapp/`. След ново обучение копирайте експортираните файлове към статичния сайт:

```powershell
Copy-Item .\malaria_anomaly_detection\web\* .\webapp\ -Recurse -Force
```

Това обновява моделните данни, параметрите, диаграмите и примерите, като запазва `webapp/index.html` и `webapp/vendor/`.

## Основни файлове

- `kazus_7_malaria_anomaly_detection.ipynb` — обучение, експерименти и оценка.
- `docs/Project_Documentation.docx` — самостоятелна проектна документация.
- `webapp/` — готово уеб приложение и активите му.
- `malaria_anomaly_detection/` — експортирани модели от последното изпълнение.
- `run_summary.json` — автоматично обобщение на резултатите.

Приложението е демонстрационен помощник за приоритизиране, не диагностичен инструмент. Решението за диагноза остава на специалиста.
