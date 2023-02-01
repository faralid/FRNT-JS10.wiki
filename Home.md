Welcome to the FRNT-JS10 wiki!
/**
 * Задание 4
 *
 * Реализовать функцию, на входе которой число с ошибкой, на выходе строка с сообщением
 * 500 => Ошибка сервера
 * 401 => Ошибка авторизации
 * 402 => Ошибка сервера
 * 403 => Доступ запрещен
 * 404 => Не найдено
 *
 * Используем: switch case
 */

//let err = 500

//let res = full(404)

//res = full(err)

console.log(full(500))


function full(num_err) {
  switch (num_err) {
    case 500:
      return "Server error";
      break;
    case 401:
      return "Ошибка авторизации";
      break;
    case 402:
      return "ошибка сервера";
      break;
    case 403:
      return "доступ запрещен";
      break;
    case 404:
      return "не найдено";
      break;
      default:
        return 'неизвестная ошибка'
  }
}
