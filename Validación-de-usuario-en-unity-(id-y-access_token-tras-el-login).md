using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using System;

public class LoginManager : MonoBehaviour
{
    void Start()
    {
        int user_id = 0;
        string access_token = "";

        string[] queryParams = Application.absoluteURL.Split('?')[1].Split('&');
        foreach (string queryParam in queryParams)
        {
            string[] keyValue = queryParam.Split('=');
            if (keyValue[0] == "user_id")
            {
                user_id = int.Parse(keyValue[1]);
            }
            else if (keyValue[0] == "access_token")
            {
                access_token = keyValue[1];
            }
        }

        if (user_id != 0 && !string.IsNullOrEmpty(access_token))
        {
            ValidateLogin(user_id, access_token);
        }
    }

    void ValidateLogin(int user_id, string access_token)
    {
        // Lógica de inicio de sesión y creación de cliente concreto.
        // en concreto se llamara al endpoint de la api para validar si es correcto
        // en caso correcto se eliminará ya ese access token y se comenzará a jugar. En caso negativo se le echará del juego. A ser posible a la pagina de la web de login con el mensaje de error de que el acceso ha sido revocado.
    }
}