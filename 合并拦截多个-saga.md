```
import {takeEvery, takeLatest, call} from 'redux-saga/effects'
import mark from './mark'
import answer from './answer'
import article from './article'
import question from './question'
import zvideo from './zvideo'
import sticky from './sticky'
import backendCanvas from './backendCanvas'
import {showNotification} from './ui'
import {UI_SHOW_NOTIFICATION} from '../ui'

export default function* () {
  yield takeEvery('*', function* (action) {
    const {type} = action
    if (type.startsWith('MARK')) yield call(mark, action)
    if (type.startsWith('ANSWER')) yield call(answer, action)
    if (type.startsWith('ARTICLE')) yield call(article, action)
    if (type.startsWith('QUESTION')) yield call(question, action)
    if (type.startsWith('ZVIDEO')) yield call(zvideo, action)
    if (type.startsWith('STICKY')) yield call(sticky, action)
    if (type.startsWith('BACKEND_CANVAS')) yield call(backendCanvas, action)
  })
  yield takeLatest(UI_SHOW_NOTIFICATION, showNotification)
}
```

