```python
from src.SeriesStorage.SeriesStorage.SQLLite import SQLLite
from src.ModelExecution.modelWrapper import ModelWrapper
from src.ModelExecution.inputGatherer import InputGatherer
from datetime import datetime, date, time
from dotenv import load_dotenv
from sqlalchemy import select

load_dotenv()


def run_test(dbIsPresistant: bool = True):
    DBM = SQLLite()

    if(not dbIsPresistant):
        DBM.drop_DB()
        DBM.create_DB()

        values = [
            {"dataSourceCode": "noaaT&C", "sLocationCode": "BHP", "dataSourceLocationCode": "8775870", "priorityOrder": 0},
            {"dataSourceCode": "noaaT&C", "sLocationCode": "packChan", "dataSourceLocationCode": "8775792", "priorityOrder": 0},
            {"dataSourceCode": "noaaT&C", "sLocationCode": "Aransas", "dataSourceLocationCode": "8775241", "priorityOrder": 0},
            {"dataSourceCode": "tcoon", "sLocationCode": "lagunamadre", "dataSourceLocationCode": "48646513645", "priorityOrder": 0}
        ]
        DBM.s_locationCode_dataSourceLocationCode_mapping_insert(values)

    tim = datetime.combine(date(2023, 9, 5), time(11, 0))
    MW = ModelWrapper('test_dspec.json')
    result = MW.make_and_save_prediction(tim)
    print(result)
    print(result.data)


run_test(False)



# from tensorflow.keras.models import load_model

# firstLayer, *_, lastLayer = load_model('./data/models/MLP-OP.h5').layers
# # firstLayer, *_, lastLayer = load_model('./data/models/test_AI.h5').layers
# print(firstLayer.input_shape)
# print(lastLayer.output_shape)

```