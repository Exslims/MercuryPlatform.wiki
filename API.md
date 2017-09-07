<table width="700px">
    <thead>
    <tr>
        <th>Path</th>
        <th>Method</th>
        <th>Description</th>
    </tr>
    </thead>
    <tbody>
    <tr>
        <td>/operations/prepare</td>
        <td>POST</td>
        <td>Подготовка сервера, отправляется джарник на подготовку</td>
    </tr>
    <tr>
        <td>/operations/startServer</td>
        <td>POST</td>
        <td>Старт сервера</td>
    </tr>
    <tr>
        <td>/operations/startUpdate</td>
        <td>POST</td>
        <td>Старт обновления</td>
    </tr>
    <tr>
        <td>/operations/stop</td>
        <td>POST</td>
        <td>Стоп сервера</td>
    </tr>
    <tr>
        <td>/informations/status</td>
        <td>WS</td>
        <td>Вебсокет на статус сервера, статус можеть быть как Ready to start ->Pending -> Online -> Stopped</td>
    </tr>
    <tr>
        <td>/informations/online</td>
        <td>WS</td>
        <td>Вебсокет на онлайн</td>
    </tr>
    <tr>
        <td>/informations/queueStatus</td>
        <td>WS</td>
        <td>Вебсокет на статус очереди, количество юзеров в очереди</td>
    </tr>
    <tr>
        <td>/informations/updateCount</td>
        <td>WS</td>
        <td>Вебсокет на количество обновлений</td>
    </tr>
    <tr>
        <td>/informations/uniqueUsers</td>
        <td>WS</td>
        <td>Вебсокет на количество уникальных пользователей</td>
    </tr>
    <tr>
        <td>/informations/versionsData</td>
        <td>WS</td>
        <td>Вебсокет на версии пользователей для диаграммы</td>
    </tr>
    <tr>
        <td>/informations/errorTracker</td>
        <td>WS</td>
        <td>Вебсокет на ошибки присылаемые с клиентов</td>
    </tr>
    </tbody>
</table>